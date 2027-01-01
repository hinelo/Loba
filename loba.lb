use std::collections::HashSet;
use std::env;
use std::fs;
use std::process::Command;

const MOD_PERGUNTE: &str = include_str!("cmd/pergunte");
const MOD_DIGA: &str = include_str!("cmd/diga");
const MOD_DRAW: &str = include_str!("cmd/draw");
const MOD_IO: &str = include_str!("cmd/io");
const MOD_TEXTO: &str = include_str!("cmd/texto");
const MOD_TABELA: &str = include_str!("cmd/tabela");

// (nome usado no .lb, arquivo em cmd/, conteudo embutido)
const MODULOS: &[(&str, &str, &str)] = &[
    ("pergunte", "cmd/pergunte", MOD_PERGUNTE),
    ("diga", "cmd/diga", MOD_DIGA),
    ("draw", "cmd/draw", MOD_DRAW),
    ("ler", "cmd/io", MOD_IO),
    ("escrever", "cmd/io", MOD_IO),
    ("acrescentar", "cmd/io", MOD_IO),
    ("existe", "cmd/io", MOD_IO),
    ("achar", "cmd/texto", MOD_TEXTO),
    ("contem", "cmd/texto", MOD_TEXTO),
    ("trocar", "cmd/texto", MOD_TEXTO),
    ("dividir", "cmd/texto", MOD_TEXTO),
    ("juntar", "cmd/texto", MOD_TEXTO),
    ("linhas", "cmd/texto", MOD_TEXTO),
    ("aparar", "cmd/texto", MOD_TEXTO),
    ("csv", "cmd/tabela", MOD_TABELA),
    ("csv_de", "cmd/tabela", MOD_TABELA),
    ("json", "cmd/tabela", MOD_TABELA),
    ("json_de", "cmd/tabela", MOD_TABELA),
    ("json_salvar", "cmd/tabela", MOD_TABELA),
    ("json_texto_de", "cmd/tabela", MOD_TABELA),
    ("pegar", "cmd/tabela", MOD_TABELA),
    ("tem", "cmd/tabela", MOD_TABELA),
    ("texto_de", "cmd/tabela", MOD_TABELA),
    ("numero_de", "cmd/tabela", MOD_TABELA),
    ("inteiro_de", "cmd/tabela", MOD_TABELA),
    ("lista_de", "cmd/tabela", MOD_TABELA),
];

// Se cs[i] == '\'' e for literal de char ('a', '\n', '\x41'), devolve o indice
// do '\'' que fecha. Se for lifetime ('a), devolve None.
fn scan_char(cs: &[char], i: usize) -> Option<usize> {
    let n = cs.len();
    if i + 1 >= n {
        return None;
    }
    if cs[i + 1] == '\\' {
        let mut j = i + 3;
        while j < n && cs[j] != '\'' {
            j += 1;
        }
        if j < n { Some(j) } else { None }
    } else if i + 2 < n && cs[i + 2] == '\'' {
        Some(i + 2)
    } else {
        None
    }
}

// cs[abre] == '('. Devolve (indice do ')', primeira virgula de nivel 0).
fn achar_chamada(cs: &[char], abre: usize) -> Option<(usize, Option<usize>)> {
    let n = cs.len();
    let mut i = abre + 1;
    let mut prof = 1i32;
    let mut corte = None;
    while i < n {
        let c = cs[i];
        if c == '"' {
            i += 1;
            while i < n {
                let d = cs[i];
                i += 1;
                if d == '\\' && i < n {
                    i += 1;
                    continue;
                }
                if d == '"' {
                    break;
                }
            }
            continue;
        }
        if c == '\'' {
            if let Some(f) = scan_char(cs, i) {
                i = f + 1;
                continue;
            }
        }
        match c {
            '(' => prof += 1,
            ')' => {
                prof -= 1;
                if prof == 0 {
                    return Some((i, corte));
                }
            }
            ',' if prof == 1 && corte.is_none() => corte = Some(i),
            _ => {}
        }
        i += 1;
    }
    None
}

fn transformar(cs: &[char], usados: &mut HashSet<String>, tem_main: &mut bool) -> String {
    let mut out = String::new();
    let n = cs.len();
    let mut i = 0usize;
    let mut depois_de_fn = false;

    while i < n {
        let c = cs[i];

        // comentario de linha
        if c == '/' && i + 1 < n && cs[i + 1] == '/' {
            while i < n && cs[i] != '\n' {
                out.push(cs[i]);
                i += 1;
            }
            continue;
        }

        // comentario de bloco (aninhado)
        if c == '/' && i + 1 < n && cs[i + 1] == '*' {
            let mut prof = 1usize;
            out.push('/');
            out.push('*');
            i += 2;
            while i < n && prof > 0 {
                if cs[i] == '/' && i + 1 < n && cs[i + 1] == '*' {
                    prof += 1;
                    out.push('/');
                    out.push('*');
                    i += 2;
                } else if cs[i] == '*' && i + 1 < n && cs[i + 1] == '/' {
                    prof -= 1;
                    out.push('*');
                    out.push('/');
                    i += 2;
                } else {
                    out.push(cs[i]);
                    i += 1;
                }
            }
            continue;
        }

        // string
        if c == '"' {
            out.push('"');
            i += 1;
            while i < n {
                let d = cs[i];
                out.push(d);
                i += 1;
                if d == '\\' && i < n {
                    out.push(cs[i]);
                    i += 1;
                    continue;
                }
                if d == '"' {
                    break;
                }
            }
            continue;
        }

        // char literal ou lifetime
        if c == '\'' {
            if let Some(f) = scan_char(cs, i) {
                while i <= f {
                    out.push(cs[i]);
                    i += 1;
                }
            } else {
                out.push('\'');
                i += 1;
            }
            continue;
        }

        // identificador
        if c.is_alphabetic() || c == '_' {
            let ini = i;
            while i < n && (cs[i].is_alphanumeric() || cs[i] == '_') {
                i += 1;
            }
            let ident: String = cs[ini..i].iter().collect();

            let mut k = i;
            while k < n && cs[k].is_whitespace() {
                k += 1;
            }
            let prox = if k < n { Some(cs[k]) } else { None };

            // função -> fn
            if ident == "função" {
                out.push_str("fn");
                depois_de_fn = true;
                continue;
            }

            // diga(...) -> diga!(...)
            if ident == "diga" {
                if prox == Some('(') {
                    out.push_str("diga!");
                    usados.insert("diga".to_string());
                    depois_de_fn = false;
                    continue;
                }
                if prox == Some('!') {
                    out.push_str("diga");
                    usados.insert("diga".to_string());
                    depois_de_fn = false;
                    continue;
                }
            }

            // pergunte("texto", var) -> let mut var = pergunte("texto");
            if ident == "pergunte" && prox == Some('(') {
                if let Some((fim, corte)) = achar_chamada(cs, k) {
                    if let Some(virg) = corte {
                        let arg1: Vec<char> = cs[k + 1..virg].to_vec();
                        let arg2: String = cs[virg + 1..fim].iter().collect();
                        let var = arg2.trim().to_string();
                        if !var.is_empty() {
                            let interno = transformar(&arg1, usados, tem_main);
                            out.push_str(&format!("let mut {} = pergunte({});", var, interno));
                            usados.insert("pergunte".to_string());
                            i = fim + 1;
                            // engole o ';' original, senao sai ";;"
                            let mut k2 = i;
                            while k2 < n && cs[k2].is_whitespace() {
                                k2 += 1;
                            }
                            if k2 < n && cs[k2] == ';' {
                                i = k2 + 1;
                            }
                            depois_de_fn = false;
                            continue;
                        }
                    }
                }
            }

            // fn main detectado fora de strings e comentarios
            if depois_de_fn && ident == "main" {
                *tem_main = true;
            }
            depois_de_fn = ident == "fn";

            // dependencia: identificador seguido de ( ou !
            if prox == Some('(') || prox == Some('!') {
                if MODULOS.iter().any(|(nome, _, _)| *nome == ident) {
                    usados.insert(ident.clone());
                }
            }

            out.push_str(&ident);
            continue;
        }

        out.push(c);
        i += 1;
    }

    out
}

fn main() {
    let args: Vec<String> = env::args().collect();
    let mut nome = String::new();
    let mut debug = false;
    let mut rodar = false;

    for a in &args {
        if a.ends_with(".lb") {
            nome = a.clone();
        } else if a == "-d" || a == "-D" {
            debug = true;
        } else if a == "-r" || a == "-R" {
            rodar = true;
        }
    }

    if nome.is_empty() {
        println!("uso: loba arquivo.lb [-d] [-r]");
        println!("  -d  mostra o rust gerado");
        println!("  -r  compila e executa em seguida");
        return;
    }

    let base = nome.strip_suffix(".lb").unwrap_or(&nome).to_string();
    let rs = format!("{}.rs", base);

    let bruto = fs::read_to_string(&nome)
        .unwrap_or_else(|e| panic!("nao consegui ler {}: {}", nome, e));

    let cs: Vec<char> = bruto.chars().collect();
    let mut usados: HashSet<String> = HashSet::new();
    let mut tem_main = false;
    let codigo = transformar(&cs, &mut usados, &mut tem_main);

    let mut out = String::new();
    out.push_str("#![allow(dead_code, unused_imports, unused_mut, unused_variables)]\n");
    if usados.contains("pergunte") {
        out.push_str("use std::io::{stdin, stdout, Write};\n");
    }

    let mut ja: HashSet<&str> = HashSet::new();
    for (nome_mod, arquivo, conteudo) in MODULOS.iter() {
        if usados.contains(*nome_mod) && ja.insert(*arquivo) {
            out.push_str(conteudo);
            out.push('\n');
        }
    }

    if tem_main {
        out.push_str(&codigo);
    } else {
        out.push_str("\nfn main() {\n");
        out.push_str(&codigo);
        out.push_str("\n}\n");
    }

    if debug {
        println!("---- gerado ----\n{}\n----------------", out);
    }

    fs::write(&rs, &out).unwrap_or_else(|e| panic!("nao consegui gravar {}: {}", rs, e));

    let ok = Command::new("rustc")
        .arg(&rs)
        .status()
        .expect("rustc nao esta no PATH");

    if !ok.success() {
        println!("falhou a compilacao de {}", rs);
        return;
    }

    if rodar {
        let bin = base.rsplit('/').next().unwrap_or(&base);
        let _ = Command::new(format!("./{}", bin)).status();
    }
}

