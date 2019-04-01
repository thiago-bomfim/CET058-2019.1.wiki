# Definição da Linguagem

São apresentadas a seguir todas as construções da linguagem proposta, incluindo declaração de variáveis, estruturas de controle, funções e demais expressões. 

**Observações:**

* Os caracteres de espaço em branco, tabulações, nova linha e retorno de carro são desconsiderados;
* Literais numéricos são qualquer número real;
* Literais de caracteres devem ser envolvidos entre aspas simples, por exemplo, `'Hello world!'`. A linguagem não suporta escape de caracteres especiais;
* Literais booleanos são denotados por `TRUE` e `FALSE`;
* Exceto declarações de funções, todos os comandos devem ser terminados com `;`;
* A linguagem não oferece suporte à arrays.


## 1. Sintaxe para declaração de variáveis

`$var1, $var2, $var3, ... ;`

Todo nome de variável deve ser precedido por um símbolo dólar `$`, 
sendo permitido apenas nomes contendo caracteres alfanuméricos acompanhados ou não do símbolo undescore `_`;

Exemplos de declarações válidas:|Exemplos de declarações inválidas:
--------------------------------|----------------------------------
`$foo`;                         |`$!bar;`
`$_bar`;                        |`$_;`
`$foo_bar, $foo, $bar;`         |`$foo#bar;`
`$baz27;`                       |`$1.2;`


## 2. Estruturas de controle

### 2.1 - Desvio Condicional

`if (<CONDICIONAL>) {<COMANDOS>}`

### 2.2 - Laço de repetição

`while (<CONDICIONAL>) {<COMANDOS>}`

## 3. Funções

### 3.1 - Definição de Funções:

`func foo($param, $param, $param, ...) {COMANDOS}`

A definição de uma função é  dividida entre cabeça e corpo. 
A cabeça deve conter a palavra chave `func` seguida do nome da função e depois a lista de parâmetros envolvidos por parênteses.
O nome da função deve ser iniciado somente com letras ou underscore `_` e a quantidade de parâmetros é indeterminada, podendo haver nenhum ou vários. Os parâmetros são definidos seguindo as mesmas regras para declaração de variáveis.
O corpo da função é definido entre chaves `{}`, sendo que no seu interior estarão os comandos.


### 3.2 Chamada de Funções

`foo($arg1, $arg2, $arg3, ...);`

Similar a definição de funções, diferindo apenas devido a ausência da palavra-chave `func` e do corpo da função,
também permite literais na lista de argumentos e é terminado com o símbolo ponto e vírgula `;`.

Exemplos de chamadas válidas:|Exemplos de chamadas inválidas:
-----------------------------|-------------------------------
diff($x, $y);                |$foo(bar);
_log('WTF', $error_message); |157($robber);
failsafe_enabled(TRUE);      |main[$args];
add_value(3);                |__();
baz();                       |baz()

## 4. Expressões

### 4.1 Atribuição

`$var1 = $var2;  ou $var1 = <EXPRESSÃO>;`

É suportado atribuir uma variável à outra ou atribuir uma expressão, sempre com o terminador `;` no final.

Exemplos:

`$foo = 'bar';`  
`$bar = $foo = 10;`  
`$sum = 2 + 2;`  
`$true = FALSE;`

### 4.2 Condicional

#### 4.2.1 São suportadas operações binárias com operadores relacionais no seguinte formato:

`<OPERANDO> <REL> <OPERANDO>`

Onde o identificador `<OPERANDO>` é uma variável ou literal e `<REL>` é um 
operador relacional do conjunto REL = {<,>,==,!=,<=,>=}.


#### 4.2.2 São suportadas duas operações lógicas binárias e uma unária nos seguintes formatos:

`<OPERANDO> & <OPERANDO>`  
`<OPERANDO> | <OPERANDO>`  
`!<OPERANDO>`

Onde `<OPERANDO>` é uma variável ou literal booleana `TRUE`/`FALSE`.

### 4.3 Operações Aritméticas

São suportadas operações binárias aritméticas no seguinte formato:

`<OPERANDO> <ART> <OPERANDO>`

Sendo `<OPERANDO>` uma variável ou literal numérico, e `<ART>` um operador
aritmético do conjunto ART = {+,-,*,/}.










