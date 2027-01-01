Para compilar o loba, tem o .sh do lobat porem é necessario o rust instalado
Para programar: rode loba file.lb para compilar e loba file.lb -r para compilar e executar

Por ser baseado em rust, provavelmente códigos em rust funcionam também em loba com pouca ou nenhuma mudança como C+ para C, mas o código abaixo deve testar e exemplificar as funções exclusivas da loba:
```
// teste_loba.lb - exercita tudo que o loba tem
// rode com: loba teste_loba.lb -r

// função definida pelo usuario (vira "fn confere")
função confere(nome: &str, ok: bool) -> u32 {
    if ok {
        diga!("  ok    {}", nome);
        0
    } else {
        diga!("  FALHA {}", nome);
        1
    }
}

let mut falhas: u32 = 0;

diga!("== diga ==");
diga!("texto direto");
diga!("{} + {} = {}", 2, 3, 2 + 3);
diga!(? vec![1, 2, 3]);
diga!();
diga!("função dentro de string continua: {}", "função");

diga!("== texto ==");
falhas += confere("achar acha", achar("abcdef", "cd") == 2);
falhas += confere("achar devolve -1", achar("abcdef", "zz") == -1);
falhas += confere("contem", contem("ola mundo", "mundo"));
falhas += confere("trocar", trocar("a-b-c", "-", "+") == "a+b+c");
let partes = dividir("a,b,c", ",");
falhas += confere("dividir tamanho", partes.len() == 3);
falhas += confere("dividir item", partes[1] == "b");
falhas += confere("juntar", juntar(&partes, "|") == "a|b|c");
falhas += confere("linhas", linhas("um\ndois\ntres").len() == 3);
falhas += confere("aparar", aparar("  oi  ") == "oi");

diga!("== json ==");
let bruto = "{\"nome\":\"lara\",\"idade\":24,\"tags\":[\"dev\",\"gamer\"],\"cfg\":{\"som\":true,\"vol\":0.75},\"nulo\":null}";
let dados = json_de(bruto);
falhas += confere("texto", texto_de(&pegar(&dados, "nome")) == "lara");
falhas += confere("inteiro", inteiro_de(&pegar(&dados, "idade")) == 24);
falhas += confere("numero", numero_de(&pegar(&dados, "cfg.vol")) == 0.75);
falhas += confere("lista indice", texto_de(&pegar(&dados, "tags.1")) == "gamer");
falhas += confere("lista tamanho", lista_de(&pegar(&dados, "tags")).len() == 2);
falhas += confere("tem campo", tem(&dados, "cfg.som"));
falhas += confere("nao tem campo", !tem(&dados, "cfg.nada"));
falhas += confere("nulo vira texto vazio", texto_de(&pegar(&dados, "nulo")) == "");
let copia = json_de(&json_texto_de(&dados));
falhas += confere("json volta igual", texto_de(&pegar(&copia, "nome")) == "lara");
json_salvar(&dados, "teste_loba.json");
let relido = json("teste_loba.json");
falhas += confere("json_salvar + json", inteiro_de(&pegar(&relido, "idade")) == 24);
diga!(? pegar(&dados, "cfg"));

diga!("== csv ==");
let tabela = csv_de("nome,idade\n\"lara, a dev\",24\nbob,30\n");
falhas += confere("csv linhas", tabela.len() == 3);
falhas += confere("csv cabecalho", tabela[0][1] == "idade");
falhas += confere("csv aspas", tabela[1][0] == "lara, a dev");
falhas += confere("csv ultima", tabela[2][1] == "30");
for linha in &tabela[1..] {
    diga!("  {} tem {} anos", linha[0], linha[1]);
}
escrever("teste_loba.csv", "a,b\n1,2\n");
falhas += confere("csv de arquivo", csv("teste_loba.csv").len() == 2);

diga!("== io ==");
escrever("teste_loba.txt", "linha um\n");
acrescentar("teste_loba.txt", "linha dois\n");
let conteudo = ler("teste_loba.txt");
falhas += confere("escrever + acrescentar + ler", conteudo == "linha um\nlinha dois\n");
falhas += confere("existe", existe("teste_loba.txt"));
falhas += confere("nao existe", !existe("nao_existe_xyz.txt"));

diga!("== draw ==");
let mut m = [[0u8; 16]; 8];
for y in 0..8 {
    for x in 0..16 {
        m[y][x] = if (x + y) % 2 == 0 { 196 } else { 21 };
    }
}
draw(&m);

diga!();
if falhas == 0 {
    diga!("TUDO OK (0 falhas)");
} else {
    diga!("{} FALHA(S)", falhas);
}

diga!("== pergunte ==");
pergunte("Digite qualquer coisa e aperte enter:", resposta);
diga!("voce digitou: [{}]", resposta);
```
