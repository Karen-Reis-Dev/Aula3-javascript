# Aula3-javascript
realizações de atividades de códigos em javascript

//atv1
let nome = "karen";
let idade = 19;
let curso = "Desenvolvimento de Sistemas";
let nota = 10;
let matriculado = true;

console.log("Nome:", nome);
console.log("Idade:", idade);
console.log("Curso:", curso);
console.log("Nota:", nota);
console.log("Matriculado:", matriculado);

console.log(typeof nome);
console.log(typeof idade);
console.log(typeof curso);
console.log(typeof nota);
console.log(typeof matriculado);

//atv2

let produto = "sabonete";
let preco = 2;
let quantidade = 200;
let disponivel = true;

console.log("Produto:", produto);
console.log("Preço:", preco);
console.log("Quantidade:", quantidade);
console.log("Disponível:", disponivel);

console.log(typeof produto);
console.log(typeof preco);
console.log(typeof quantidade);
console.log(typeof disponivel);

//atv3

let cidade = "Juiz de Fora";
let populacao = 500000;
let possuiShopping = true;
let temperatura = 24.5;
//string
//number
//boolean
//number
console.log(typeof cidade);
console.log(typeof populacao);
console.log(typeof possuiShopping);
console.log(typeof temperatura);

//atv4

let jogador = "Lucas";
let nivel = 15;
let moedas = 850;
let online = true;
let possuiarmadura = true;
let poder = 60

console.log("Jogador: ", jogador);
console.log("Nível: ", nivel);
console.log("Moedas: ", moedas);
console.log("Online: ", online);
console.log("possui armadura: ", possuiarmadura);
console.log("quantidade de poder: ",poder);

//atv5

Crie suas variáveis abaixo

let nome = "Souza";
let cidade = "ibuapuera";
let idade = 67;
let conta = 123234545;
let cadastro = true;
let limitedisponivel = false;

console.log("--- INFORMAÇÕES DO CLIENTE ---")
console.log("nome: ", nome);
console.log("cidade: ", cidade);
console.log("idade: ", idade);
console.log("conta: ", conta);
console.log("É cadastrado: ", cadastro);
console.log("Possui limite disponível: ",limitedisponivel);
console.log(typeof nome);
console.log(typeof cidade);
console.log(typeof idade);
console.log(typeof conta);
console.log(typeof cadastro);
console.log(typeof limitedisponivel);

//atv6

let pontos = 100;

console.log("Pontuação inicial:", pontos);


 pontos = 150;
console.log("Nova pontuação:", pontos);

pontos = 200;

console.log("terceira pontuação:", pontos);

//atv7

let produto = "Teclado";
let preco = 100;

console.log("Preço inicial: R$",preco+",00");

// complete abaixo
preco = 120;
console.log("com aumento: R$", preco+",00");

preco = 110;
console.log("após redução: R$", preco+",00");

//atv8

let tarefa = "Estudar JavaScript";
let concluida = true;

console.log(tarefa);
console.log("Concluída:", concluida);

//atv9

let saldo = 1000;
console.log("Saldo Inicial: R$", saldo+",00");

saldo = 1500;
console.log("Novo Saldo: R$", saldo+",00");

saldo = 1300;
console.log("Novo Saldo: R$", saldo+",00");

saldo = 2000;
console.log("Saldo Final: R$", saldo+",00");

//atv10

let idade = 18;
idade = 19;

console.log(idade);

//atv11

let pessoa = {
  nome: "Carlos",
  idade: 22,
  cidade: "São Paulo"
 
};

pessoa.profissão = "radialista";

console.log(pessoa.nome);
console.log(pessoa.idade);
console.log(pessoa.cidade);
console.log(pessoa.profissão);

//atv12

let produto = {
  nome: "Notebook",
  preco: 3500,
  estoque: 10
};

console.log("Produto:", produto.nome);
console.log("Preço:", produto.preco);
console.log("Estoque:", produto.estoque);

//atv13

let personagem = {
  nome: "Arthas",
  vida: 100,
  ataque: 30,
  vivo: true
};

console.log("nome:", personagem.nome);
console.log("vida:", personagem.vida);
console.log("ataque:", personagem.ataque);
console.log("vivo:", personagem.vivo);

//atv14

let jogador = {
  nome: "Pedro",
  pontos: 100
};


console.log("Pontuação Inicial: ",jogador.pontos);

jogador.pontos = 200;
jogador.nivel = 10;

console.log("Pontuação Final: ",jogador.pontos);
console.log("Nível: ",jogador.nivel);


console.log(jogador.nome + " está no nível " + jogador.nivel + " com " + jogador.pontos + " pontos.");

//atv15

let computador = {
   marca: "hp",
   processador: "Intel Core i5",
   memoriaRam: 32,
   ligado: true
 };

 console.log("computador");
 console.log("marca:", computador.marca);
 console.log("processador:", computador.processador);
 console.log("memoria Ram:", computador.memoriaRam + " GB");
 console.log("está ligado :", computador.ligado);

//atv26

let idade = 17;

Crie a condição abaixo

if (idade>=18) {
    console.log("você é maior de idade!")
}

//atv27

let nota = 8.5;

if (nota>=7) {
  console.log("Aluno aprovado!");
}

//atv28

let produto = {
  nome: "Teclado",
  estoque: 0
};

// Verifique o estoque
if (produto.estoque>=1){
    console.log(produto.estoque)
}

//atv29

let valorCompra = 300;
let desconto = 0.9*valorCompra

Calcule e mostre o valor com desconto

if (valorCompra>200){
    console.log(desconto)
}else{
    console.log("O valor não é suficiente!")
}

//atv30

let usuarioAtivo = false;
let senhaValida = true;

Combine as duas condições

if(usuarioAtivo && senhaValida == true){
    console.log("Acesso Liberado!")
}else{
    console.log("Acesso Negado!")
}

//atv31

let nota = 2;

if (nota >= 7) {
  console.log("Aprovado");
} else if (nota >= 5 ) {
  console.log("Recuperação");
} else {
  console.log("Reprovado");
}

//atv32

let idade = 60;

Crie as condições para as quatro faixas

if (idade < 12) {
  console.log("criança");

} else if (idade < 18 ) {
  console.log("adolescente");

} else if (idade < 60 ) {
  console.log("adulto");

} else {
  console.log("idoso ");
}
