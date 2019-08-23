# Check out the instructions needed to execute the projects.

## Directory Part_1
### Inside the src directory
1. Compiler Code
   > flex scanner.l && gcc lex.yy.c -o scanner

2. Run Code with the input file
   > ./scanner < input

3. Output is
  >  * Type: 985	Symbol: func foo
> * Type: 981	Symbol: (
> * Type: 980	Symbol: )
> * Type: 983	Symbol: {
> * Type: 986	Symbol: $var
> * Type: 987	Symbol: =
> * Type: 999	Symbol: 0
> * Type: 984	Symbol: ;
> * Type: 978	Symbol: while
> * Type: 981	Symbol: (
> * Type: 986	Symbol: $var
> * Type: 976	Symbol: <
> * Type: 999	Symbol: 5
> * Type: 980	Symbol: )
> * Type: 983	Symbol: {
> * Type: 986	Symbol: $var
> * Type: 987	Symbol: =
> * Type: 986	Symbol: $var
> * Type: 998	Symbol: +
> * Type: 999	Symbol: 1
> * Type: 984	Symbol: ;
> * Type: 982	Symbol: }
> * Type: 977	Symbol: return
> * Type: 986	Symbol: $var
> * Type: 984	Symbol: ;
> * Type: 982	Symbol: }


***

## Directory Part_2
### Inside the bison directory
####1. parser_de_expressões 
1. Compiler Code
    > make

2. Run Code 
    > ./parser.x

3. Input
    > 2*3+4

4. Output is 
    > = 10

***

#### 2. print_tree 
1. Compiler Code
    > make

2. Run Code 
    > ./parser.x

3. Input
    > 2*3+4

4. Output is 
    > (+)direita>(4)direita>***esquerda>***esquerda>(*)direita>(3)direita>***esquerda>***esquerda>(2)direita>***esquerda>***


***
####3. tree
 
1. Compiler Code
    > make

2. Run Code 
    > ./parser.x

3. Input
   > 4+6

   > 2*3+4

   > $x + $y

   > $x - $y

   > $x * $y

   > $x / $y

   > $x < $y

   > $x > $y

   > $x <= $y

   > $x >= $y


4. Output is 
    > [exp[fator[2][*][3]][+][4]]

    > [exp[$x][+][$y]]

    > [exp[$x][-][$y]]

    > [fator[$x][*][$y]]

    > [fator[$x][/][$y]]

    > [exp[$x][<][$y]]

    > [exp[$x][>][$y]]

    > [exp[$x][<=][$y]]

    > [exp[$x][>=][$y]]

5. Copy and paste each line of input into the site [Syntax Tree Generator](http://mshang.ca/syntree/) to view the tree.
***