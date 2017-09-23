# <center> LIPPE </center>
# <center> MANUAL DE REFERÊNCIA </center>

<br/><br/><br/>

## <center> Octavio Vieira de Aguiar </center>

<br/><br/><br/>

# Sumário

1. [Introdução](#introducao)

2. [Estrutura geral de um programa](#estrutura-geral)

3. [Comentários](#comentarios)

    3.1. [Comentário de linha](#comentario-linha)

    3.2. [Comentário de bloco](#comentario-bloco)

4. [Identificadores](#identificadores)

5. [Tipos de dados](#tipos-dados)

6. [Delimitador de comando](#delimitador-comando)

7. [Constantes](#constantes)

8. [Variáveis](#variaveis)

9. [Bloco de comandos](#bloco-comandos)

10. [Rotinas](#rotinas)

    10.1. [Assinatura](#assinatura)

    10.2. [Lista de parâmetros](#lista-parametros)

    10.3. [Parâmetro de referência](#parametro-referencia)

    10.4. [Parâmetro constante](#parametro-constante)

    10.5. [Função](#funcao)

    10.6. [Procedimento](#procedimento)

11. [Operadores](#operadores)

    11.1. [Operadores aritméticos](#operadores-aritmeticos)

    11.2. [Operadores lógicos](#operadores-logicos)

    11.3. [Operadores relacionais](#operadores-relacionais)

    11.4. [Operador de atribuição](#operador-atribuicao)

    11.5. [Precedência das operações](#precedencia)

12. [Entrada e saída](#entrada-saida)

    12.1. [Saída](#saida)

    12.2. [Entrada](#entrada)

13. [Estruturas de decisão](#estruturas-decisao)

    13.1. [Estrutura SE](#estrutura-se)

    13.2. [Estrutura CASO](#estrutura-caso)

14. [Estruturas de repetição](#estruturas-repeticao)

    14.1. [Estrutura ENQUANTO](#estrutura-enquanto)

    15.1. [Estrutura REPITA](#estrutura-repita)

15. [Arranjos](#arranjos)

    15.1. [Tipo arranjo](#tipo-arranjo)

    15.2. [Tamanho das dimensões](#tamanho-dimensoes)

    15.3. [Arranjos Literais](#arranjos-literais)

    15.4. [Declaração de constantes do tipo arranjo](#constantes-arranjo)

    15.5. [Declaração de variaveis do tipo arranjo](#variaveis-arranjo)

    15.6. [Declaração de parâmetros do tipo arranjo](#parametros-arranjo)

16. [Sensibilidade ao caso](#sensibilidade-caso)

17. [Suporte a recursividade](#recursividade)

18. [Rotinas prédefinidas](#rotinas-predefinidas)

    18.1. [Rotinas matemáticas](#rotinas-matematicas)

    18.2. [Rotinas de texto](#rotinas-texto)

    18.3. [Rotinas de caractere](#rotinas-caractere)

    18.4. [Rotinas utilitárias](#rotinas-utilitarias)

    18.5. [Rotinas de entrada e saída](#rotinas-entrada-saida)

19. [Conclusão](#conclusao)


<div id='introducao'/>

# 1. Introdução

Este manual tem por objetivo as estruturas e construções da linguagem de programação LIPPE (Linguagem de Programação em Português Estruturado), bem como seu uso.

<div id='estrutura-geral'/>

# 2. Estrutura geral de um programa

Um programa deve iniciar com a declaração do programa, seguido, opcionalmente, da declaração de constantes globais, declaração de variáveis globais, definição de rotinas, declaração de constantes locais, declaração de variáveis locais e obrigatoriamente do bloco de comandos do programa.

As declarações supracitadas, devem ser estruturadas conforme abaixo.

``` js
programa nome_programa;
constantes /* ( opcional ) */
	//declaração de constantes globais
variaveis /* ( opcional ) */
	//declaração de variáveis globais
rotinas /* ( opcional ) */
//declaração de rotinas
variaveis /* ( opcional ) */
//declaração de constantes locais
constantes /* ( opcional ) */
//declaração de constantes locais
inicio
	//comandos
fim;
```
Cada uma dessas declarações será definida posteriormente neste manual.

<div id='comentarios'/>

# 3. Comentários

Dois tipos de comentários são suportados: Os comentários de linha e os comentários de bloco.

<div id='comentario-linha'/>

## 3.1. Comentário de linha

Para comentar uma linha, deve-se colocar o símbolo `//` antes da mesma.

``` // Linha comentada ```

<div id='comentario-bloco'/>

## 3.2. Comentário de bloco

Para comentar uma um bloco, ele deve estar compreendido entre os símbolos `/*` e `*/`

``` /* Bloco comentado */ ```

<div id='identificadores'/>

# 4. Identificadores

A definição de identificadores deve seguir as seguintes diretivas:

+ O primeiro caractere deve ser uma letra ou sublinha.
+ Os demais caracteres devem ser letras, algarismos ou sublinhas.
+ Não deve conter caracteres acentuados, cedilha, símbolos ou outros caracteres especiais.
+ Não deve ser uma palavra reservada.
+ Não deve ser igual a uma das rotinas predefinas.

``` js
Abacaxi
usuario
_carro
Pe_De_Cabra
area51
```

<div id='tipos-dados'/>

# 5. Tipos de dados

LIPPE é uma linguagem fortemente tipada. Ela oferece os tipos de dado apresentados pela tabela abaixo.

Tipo | Tamanho | Faixa de valores
--- | --- | ---
Inteiro | 4 Bytes | -2147483648 a 2147483647
Caractere | 1 Byte | 1 a 255 (ASCII)
Real | 8 Bytes | 12 digitos de precisão
Logico | 1 Byte | *verdadeiro* ou *falso*
Texto | 0 a 255 Bytes | Até 255 caracteres

<div id='delimitador-comando'/>

# 6. Delimitador de comando

Todo comando em lippe, deve ter seu fim sinalizado pelo caractere `;`.

```
faca_isso();
```

<div id='constantes'/>

# 7. Constantes

As constantes precisam ser definidas antes de serem usadas. 

Para declarar uma constante, define-se seu identificador seguido do símbolo `<-` e seu valor. 

O tipo de dado será inferido.

``` js
PI <- 3.14;
MASCULINO <- 'M';
```

A definição também pode apresentar o tipo de dado explicitado. 

Para isso, coloca-se após o identificador o símbolo `:` seguido do tipo de dado.

``` js
PI : Real <- 3.14;
MASCULINO : Caractere <- 'M';
```

<div id='variaveis'/>

# 8. Variáveis

As variáveis precisam ser declaradas antes de serem usadas. 

Para declarar uma variáveis, define-se seu identificador seguido do símbolo `:` e seu tipo de dado.

``` js
quantidade : Inteiro;
sexo : Caractere;
```

Múltiplas variáveis de um mesmo tipo podem ser declaradas colocando vários identificadores separados por vírgula antes do símbolo `:` seguido do tipo de dado.

``` js
quantidade, indice : Inteiro;
preco, tamanho : Real;
```

As variáveis também podem ser inicializadas em sua declaração. 

Para isso, deve-se incluir o símbolo `<-` seguido do valor ao fim da declaração.

``` js
quantidade, indice : Inteiro <- 5;
sexo : Caractere <- 'M';
```

<div id='bloco-comandos'/>

# 9. Bloco de comandos

Um bloco de comando é composto por comandos e/ou estruturas.

Um bloco de comando é delimitado pelas palavras `inicio` e `fim`.

Em casos, onde um bloco de comandos for composto de um só comando, nas estruturas de decisão e repetição, as palavras `inicio` e `fim` podem ser omitidas.

<div id='rotinas'/>

# 10. Rotinas

Uma rotina é composta do tipo de rotina, seguido de sua assinatura, seguida, opcionalmente, pelo bloco de constantes da rotina, bloco de variáveis da rotina e obrigatoriamente o bloco de comandos da rotina.

``` js
{tipo da rotina} {assinatura}
constantes /* ( opcional ) */
	//declaração de constantes locais
variaveis /* ( opcional ) */
	//declaração de variaveis locais
inicio
	// comandos
fim;
```

<div id='assinatura'/>

## 10.1. Assinatura

A assinatura de uma rotina é composta pelo seu identificador seguido da sua lista de parâmetros. 

A lista de parâmetros deve estar compreendida entre parênteses.

``` js
identificador_rotina ( param1 : Inteiro; param2 : Real )
```

<div id='lista-parametros'/>

## 10.2. Lista de parâmetros

A declaração de um parâmetro é composta do seu identificador seguido do símbolo `:` e o tipo de dado do parâmetro.

``` js
( tamanho : Real )
```

No caso de parâmetros consecutivos de um mesmo tipo, pode-se colocar seus identificadores separados por vírgula seguido do símbolo `:` e do tipo de dado.

``` js
( base , altura : Real )
```

Os parâmetros de uma lista são separados pelo símbolo `;` na lista de parâmetros.

``` js
( idade : Inteiro ; nome : Texto )
( quantidade : Inteiro ; preco , lucro : Real )
```

<div id='parametro-referencia'/>

## 10.3. Parâmetro de referência

Para definir um parâmetro de referência, deve-se colocar a palavra `ref` antes do parâmetro.

``` js
( ref elemento : Inteiro )
```

No caso de parâmetros de referência consecutivos de um mesmo tipo, pode-se colocar seus identificadores separados por vírgula.

``` js
( ref x , y : Real )
```

<div id='parametro-constante'/>

## 10.4. Parâmetro constante

Para definir um parâmetro constante, deve-se colocar a palvra `const` antes do parâmetro.

``` js
( const elemento : Inteiro )
```

No caso de parâmetros constantes consecutivos de um mesmo tipo, pode-se colocar seus identificadores separados por vírgula.

``` js
( const x , y : Real )
```

<div id='funcao'/>

## 10.5. Função

Um dos tipos de rotinas é a função. 

Para declarar uma função, deve-se usar a palavra `funcao` seguida da sua assinatura, o símbolo `:` e seu tipo de retorno.

``` js
funcao somar( op1 , op2 : Real ) : Real;
```

<div id='procedimento'/>

## 10.6. Procedimento

O outro tipo de rotina é o procedimento. 

Para declarar um procedimento, deve-se usar a palavra `procedimento` seguida de sua assinatura.

```
procedimento exibir_monetario( valor : Real );
```

<div id='operadores'/>

# 11. Operadores

A linguagem oferece quatro classes de operadores: Aritméticos, Lógicos, Relacionais e de Atribuição.

<div id='operadores-aritmeticos'/>

## 11.1. Operadores aritméticos

Os operadores aritméticos e suas informações estão apresentadas na tabela abaixo.

Operador | Descrição | Sintaxe | Operados | Tipo
--- | --- | --- | --- | ---
+ | Adição | a + b | Inteiro / Real | Binário
- | Subtração | a - b | Intero / Real | Binário
* | Multiplicação | a * b | Inteiro / Real | Binário
/ | Divisão | a / b | Inteiro / Real | Binário
**mod** | Módulo | a **mod** b | Inteiro | Binário
**inc** | Incremento | **inc** a | Inteiro | Unário
**dec** | Decremento | **dec** a | Inteiro | Unário
+ | Mais | + a | Inteiro / Real | Unário
- | Menos | - a | Inteiro / Real | Unário

<div id='operadores-logicos'/>

## 11.2. Operadores lógicos

Os operadores lógicos e suas informações estão apresentadas na tabela abaixo.

Operador | Descrição | Sintaxe | Operados | Tipo
--- | --- | --- | --- | ---
**neg** | Negação | **neg** a | Lógico | Unário
**e** | Conjunção | a **e** b | Lógico | Binário
**ou** | Disjunção | a **ou** b | Lógico | Binário
**ouex** | Disjunção exclusiva | a **ouex** b | Lógico | Binário

<div id='operadores-relacionais'/>

## 11.3. Operadores relacionais

Os operadores relacionais e suas informações estão apresentadas na tabela abaixo.

Operador | Descrição | Sintaxe | Operados | Tipo
--- | --- | --- | --- | ---
= | Igual | a = b | Qualquer tipo primitivo | Binário
# | Diferente | a # b | Qualquer tipo primitivo | Binário
> | Maior | a > b | Qualquer tipo primitivo | Binário
< | Menor | a < b | Qualquer tipo primitivo | Binário
>= | Maior ou igual| a >= b | Qualquer tipo primitivo | Binário
<= | Menor ou igual | a <= b | Qualquer tipo primitivo | Binário

<div id='operador-atribuicao'/>

## 11.4. Operador de atribuição
O operadore de atribuição e suas informações estão apresentadas na tabela abaixo.

Operador | Descrição | Sintaxe | Operados | Tipo
--- | --- | --- | --- | ---
<- | Atribuição | a <- b | Qualquer tipo primitivo | Binário

<div id='precedencia'/>

## 11.5. Precedência das operações

A tabela abaixo apresenta a ordem de execução dos operadores.

Ordem | Operação
--- | ---
1ª | ( *expressão* )
2ª | *função*
3ª | **neg**
4ª | **inc** **dec**
5ª | * / **mod**
6ª | + -
7ª | > < >= <=
8ª | = #
9ª | **e**
10ª | **ou** **ouex**
11ª | <-

<div id='entrada-saida'/>

# 12. Entrada e saída

Existem duas construções para efetuar entra e saída não formatadas: as construções `leia` e `escreva`.

<div id='saida'/>

## 12.1. Saída

A saída de dados se dá por meio do uso da construção `escreva`, que recebe por parâmetro o que deve ser enviado à saída padrão.

``` js
escreva( "Ola" );
```

Múltiplas saídas podem ser feitas em um único comando. Para isso, deve-se separar os parâmetros por vírgula.

``` js
escreva( "Ola", nome );
```

<div id='entrada'/>

## 12.2. Entrada

A entrada de dados se dá por meio do uso da construção `leia`, que recebe por parâmetro a variável que receberá o valor informado na entrada padrão.

``` js
leia( variavel );
```

Múltiplas entradas podem ser feitas em um único comando. Para isso, deve-se separar os parâmetros por vírgula.

``` js
leia( idade , nome );
```

<div id='estruturas-decisao'/>

# 13. Estruturas de decisão

A linguagem oferece duas estruturas de decisão ou de desvio condicional: a estrutura `SE` e a estrutura `CASO`.

<div id='estrutura-se'/>

## 13.1. Estrutura SE

A estrutura `Se` é constituída da palavra `se`, uma condição booleana, a palavra `entao` e um bloco de comandos.

O bloco será executado se a condição for verdadeira.

``` js
se condicao entao
inicio
	//comandos
fim;
```
A estrutura `SE` pode apresentar opcionalmente a cláusula `SENÃO`, que executa um bloco de comandos no caso da condição não ser verdadeira. 

Para usar a cláusula `SENÃO`, deve-se colocar, no final da estrutura, a palavra `senao` seguida de um bloco de comandos.

``` js
se condicao entao
inicio
	//comandos
fim;
senao
inicio
	//comandos
fim;
```

<div id='estrutura-caso'/>

## 13.2. Estrutura CASO

A estrutura `CASO` é constituída da palavra `caso`, um escalar (inteiro ou caractere), a palavra `seja`, a palavra `inicio`, uma lista de casos e a palavra `fim`.

Cada caso é formado por um literal seguido do símbolo `:` e um bloco de comandos.

O bloco executado é aquele cujo valor do literal que antecede o símbolo `:` casa com o valor do escalar passado para estrutura.

``` js
caso escalar seja
inicio
	0: inicio /*comandos*/ fim;
	5: inicio /*comandos*/ fim;
	10: inicio /*comandos*/ fim;
fim;
```
Opcionalmente, a estrutura `CASO` pode apresentar a cláusula `SENÃO`, que executará um bloco de comandos caso nenhum dos literais dos casos casarem com o escalar passado.

Para usar a clausula `SENÃO`, deve-se colocar a palavra `senao` seguida de um bloco de comandos depois do ultimo caso.

``` js
caso escalar seja
inicio
	0: inicio /*comandos*/ fim;
	5: inicio /*comandos*/ fim;
	10: inicio /*comandos*/ fim;
	senao inicio /*comandos*/ fim;
fim;
```

<div id='estruturas-repeticao'/>

# 14. Estruturas de repetição

A linguagem oferece duas estruturas de repetição: a estrutura `ENQUANTO` e a estrutura `REPITA`.

<div id='estrutura-enquanto'/>

## 14.1 Estrutura ENQUANTO

A estrutura Enquanto é constituída da palavra `enquanto`, uma condição booleana, a palavra `face` e um bloco de comandos. 

Ele executará o bloco enquanto a condição for verdadeira.

``` js
enquanto condicao faca
inicio
	//comandos
fim;
```

<div id='estrutura-repita'/>

## 14.2 Estrutura REPITA

A estrutura `REPITA` é constituída da palavra `repita`, um bloco de comandos, a palavra `ate` e uma condição booleana. 

Ele executará o bloco e o repetirá até que a condição seja verdadeira.

``` js
repita
inicio
	//comandos
fim
ate condicao;
```

<div id='arranjos'/>

# 15. Arranjos

Além dos tipos primitivos, a linguagem oferece os tipos de arranjo.

<div id='tipo-arranjo'/>

## 15.1. Tipo arranjo

Um tipo arranjo é declarado definindo-se a palavra `arranjo`, os tamanhos das dimensões, a palavra `de` e o tipo de dado do arranjo.

```
arranjo [2,3] de inteiro
```

<div id='tamanho-dimensoes'/>

## 15.2. Tamanhos das dimensões

Os tamanhos das dimensões são definidos por uma lista de inteiros separados por vírgula, onde cada inteiro representa o tamanho da dimensão correspondente à sua posição na lista.

``` js
arranjo 
[2, //tamanho da dimensão 1
 3] //tamanho da dimensão 2
de inteiro
```

<div id='arranjos-literais'/>

## 15.3. Arranjos literais

Um arranjo literal é composto pelos valores de suas dimensões separadas por vírgula. 

No caso de mais de uma dimensão, o literal deve ser escrito como um arranjo onde cada uma de suas posições é outro arranjo literal e assim por diante.

``` js
(1,2,3) //arranjo [3] de inteiro
((1,2,3),(4,5,6)) //arranjo [2,3] de inteiro
```

<div id='constantes-arranjo'/>

## 15.4. Declaração de constantes do tipo arranjo

Para declarar uma constante do tipo arranjo, deve-se definir seu identificador, seguido do símbolo `:` da declaração do tipo arranjo, do símbolo `<-` e de um arranjo literal.

``` js
ac : arranjo [2,3] de caractere <- (('a','b','c'),('d','f','g'));
```

<div id='variaveis-arranjo'/>

## 15.5. Declaração de variaveis do tipo arranjo

Para declarar uma variável do tipo arranjo, deve-se definir seu identificador, seguido do símbolo `:` da declaração do tipo arranjo.

``` js
av : arranjo [2,3] de real;
```
Uma variável do tipo arranjo também pode ser inicializada em sua declaração. 

Para isso, deve-se incluir o símbolo `<-` seguido do arranjo literal ao fim da declaração.

``` js
av : arranjo [2,2] de real <- ((1.2,2.5),(3.0,4.7));
```

<div id='parametros-arranjo'/>

## 15.6. Declaração de parâmetros do tipo arranjo

Para declarar um parâmetro do tipo arranjo, deve-se colocar seu identificador, seguido do símbolo `:`, a palavra `arranjo`, uma lista de vírgulas compreendidas entre colchetes, a palavra `de` e o tipo do arranjo.

O número de vírgulas acrescido de um corresponde ao número de dimensões do arranjo a ser recebido por parâmetro.

``` js
procedimento( a : arranjo [,,] de texto ); //arranjo de 3 dimensões
```

<div id='sensibilidade-caso'/>

# 16. Sensibilidade ao caso

A linguagem não é sensivel ao caso, ou seja, não diferência maiusculas e minusculas.

<div id='recursividade'/>

# 17. Suporte a recursividade

A linguagem suporta a chamada recursiva de rotinas.

```
funcao fatorial( numero : inteiro ): inteiro;
inicio
    se numero = 0 ou numero = 1 entao
        retorne 1;
    retorne numero * fatorial( numero - 1 );
fim;
```

<div id='rotinas-predefinidas'/>

# 18. Rotinas prédefinidas

A linguagem oferece cinco categorias de rotinas prédefinidas: matemática, texto, caractere, utilitário, entrada e saída.

<div id='rotinas-matematicas'/>

## 18.1. Rotinas matemáticas

As rotinas matemáticas e suas informações se encontram na tabela abaixo.

Rotina | Descrição / Funcionalidade
--- | ---
abs( numero : real ) : real; | Valor absoluto
pot( base , expoente : real) : real; | Potência
sen( numero : real ) : real; | Seno
cos( numero : real ) : real; | Cosseno
tan( numero : real) : real; | Tangente
exp( numero : real) : real; | Exponencia
log( logaritmando , base : real) : real; |Logaritmo
ln( logaritmando : real) : real; | Logaritmo natural
rzq( numero : real ) : real; | Raiz quadrada
piso( numero : real ) : inteiro; | Piso
teto( numero : real ) : inteiro; | Teto
aleat( ini_interv , fim_interv : inteiro) : inteiro; | Valor aleatório

<div id='rotinas-texto'/>

## 18.2. Rotinas de texto

As rotinas de texto e suas informações se encontram na tabela abaixo.

Rotina | Descrição / Funcionalidade
--- | ---
compr( texto : texto ) : inteiro; | Comprimento / numero de caracteres
concat( texto_1 : texto; ... ; texto_N : texto ) : texto; | Concatenação
cmp( texto_1 , texto_2 : texto) : inteiro; | Comparação alfabética
maiuscs( text : texto ) : texto; | Transformação para caixa alta.
minuscs( texto : texto ) : texto; | Transformação para caixa baixa.
format( numero : real ; precisao : inteiro) : texto; | Formatação da precisão de um Número de Ponto Flutuante.

<div id='rotinas-caractere'/>

## 18.3. Rotinas de caractere

As rotinas de caractere e suas informações se encontram na tabela abaixo.

Rotina | Descrição / Funcionalidade
--- | ---
carac( codigo_ascii : inteiro ) : caractere; | Caractere referente ao código ASCII.
ascii( caracter : caractere ) : inteiro; | Código ASCII referente ao caractere.
maiusc( letra : caractere ) : caractere; | Transformação para Maiúsculo.
minusc( letra : caractere ) : caractere; | Transformação para Minúsculo.

<div id='rotinas-utilitarias'/>

## 18.4. Rotinas utilitárias

As rotinas utilitárias e suas informações se encontram na tabela abaixo.

Rotina | Descrição / Funcionalidade
--- | ---
limpar( ); | Limpa o console.
pausar( ); | Pausa a execução do programa até a tecla `ENTER` ser pressionada.

<div id='rotinas-entrada-saida'/>

## 18.5. Rotinas de entrada e saída

As rotinas de entrada e saída e suas informações se encontram na tabela abaixo.

Rotina | Descrição / Funcionalidade
--- | ---
leia( variavel_1 , ... , variavel_N : tipo ); | Carrega os dados da entrada padrão para as variáveis passadas.
escreva( expressao_1 , ... , expressao_N : tipo ); | Envia para a saída padrão os dados passados.


<div id='conclusao'/>

# 19. Conclusão

Este manual apresentou de forma pragmática as estruturas e construções da linguagem LIPPE, bem como suas variações e forma de uso.

<br/><br/><br/>
___
