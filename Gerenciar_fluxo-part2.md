## Implementar fluxo de programa 
- **Iterar em itens de coleção e de matriz; programar decisões usando instruções switch, se/então e operadores; avaliar expressões**

Você pode entender como controlar o fluxo do programa usando estruturas de decisão e repetição. Esses são os principais componentes de um aplicativo escrito em C. O C# oferece algumas instruções que podem ser usadas quando você precisa tomar uma decisão em seu aplicativo, incluindo verificar se o usuário digitou a senha correta, garantir que um determinado valor esteja dentro do alcance ou uma das inúmeras outras possibilidades. 

Além de tomar decisões, outra tarefa comum é trabalhar com coleções. O C# possui recursos que ajudam a trabalhar com coleções, permitindo que você itere sobre coleções e acesse itens individuais.

Em qualquer linguagem de programação, declarações são as construções de código que fazem com que o aplicativo execute uma ação. Em C# divide as declarações em dois tipos básicos:. 
1.	**Instruções simples**: são aquelas que terminam com ponto-e-vírgula (;) e são normalmente usadas para ações do programa, como as seguintes:
a.	Declarando variáveis (declarações)
b.	Atribuindo valores a variáveis (instruções de atribuição)
c.	Chamando o método no seu código
d.	Instruções de ramificação que alteram o fluxo do programa
2.	**Instruções complexas**: são aquelas que podem ou incluirão uma ou mais instruções simples em um bloco de código cercado por chaves: {}. Instruções complexas típicas são aquelas que são loops e estruturas de decisão abordadas a seguir como foreach (), if (), switch, do () e assim por diante.

O C# oferece várias instruções de controle de fluxo que ajudam a determinar o caminho que seu aplicativo segue. Normalmente, todas as instruções de um programa são executadas a partir de de cima para baixo. O fluxo de controle ajuda nosso programa a executar ou pular um bloco de código, ajuda a repetir um código até que uma condição seja satisfeita e ajuda nosso controle a saltar para qualquer lugar do código. Mas em um aplicativo real, controlamos o fluxo de execução, apresentando:

|     Estrutura           |         |         Instruções       |       |         |
|-------------------------|-------------------|----------------|------------------|----|
|     Decisão/Condição    |     If   else     |     switch     |     coalescência   nula (??)    |     condicional   ternário (? :)    |
|     Repetição           |     for           |     foreach    |     while        |     do   while       |
|     Jump                |     break         |     goto       |     continue                    |         |

Usando essas construções, você pode criar aplicativos flexíveis que permitem executar comportamentos diferentes, dependendo das circunstâncias

### ESTRUTURA DECISÃO/CONDIÇÃO

Instruções condicionais em C # são aquelas que avaliam uma condição e, em seguida, executam uma ação, não executam nenhuma ação ou escolhem entre as ações disponíveis para execução. Para avaliar condições, o C # fornece o seguinte: 
- **Operadores relacionais**
- **Expressions Expressões booleanas**
- **Operadores lógicos**
- **Operator Um operador condicional (operador ternário)**

As condições no seu programa C# permitem comparar valores, normalmente mantidos em variáveis, mas também constantes e literais. Uma variável é um local nomeado na memória que permite armazenar um valor para uso posterior. Isso é chamado de variável porque você pode alterar o conteúdo sempre que quiser. Uma constante é como uma variável, pois é um local de memória nomeado usado para armazenar um valor, mas você não pode alterar o valor à vontade. Ele aceita um valor quando você o declara e mantém esse valor durante toda a vida útil do tempo de execução do seu programa. Literais são valores que, literalmente, são o que são. Exemplos de literais são 1, 25, 'c' e "strings". Você não pode e não atribui outros itens a literais; você pode atribuir literais apenas a variáveis de constantes.

A execução do seu programa pode ser controlada com base nessas comparações. Para usar efetivamente esses conceitos em seus programas, você precisa entender os operadores lógicos de comparação disponíveis (os operadores executam uma operação com valores). A tabela a seguir  mostra os operadores relacionais e de igualdade em C#.

|     Operator    |     Descrição                |     Example     |
|-----------------|------------------------------|-----------------|
|     <           |     Menor que                |     x < 42;     |
|     >           |     Maior que                |     x > 42;     |
|     <=          |     Menos que ou igual a     |     x <= 42;    |
|     >=          |     Melhor que ou igual a    |     x >= 42;    |
|     ==          |     Igual a                  |     x == 42;    |
|     !=          |     Diferente de             |     x != 42;    |

Sempre que vir o operador = em C#, lembre-se de que ele é um operador de atribuição e não um operador de comparação. O C# usa dois sinais = juntos (==) para denotar igualdade. Portanto, 2 = 2 não é o mesmo que 2 == 2. O primeiro não é realmente aceito em C# porque tenta atribuir um literal a um literal, o que não é possível. Um literal em C # é um valor real em oposição a uma variável. No entanto, 2 == 2 é válido em C# e está avaliando se o literal 2 é igual ao literal 2. Nesse caso, é e o resultado é um valor true para a comparação. O operador relacional final é o operador!=, O que significa que não é igual. A expressão 2 != 42 retornaria true porque o valor literal 2 não é igual ao valor literal 42.

### Expressões Booleanas

Ao trabalhar com instruções de controle de fluxo, você trabalhará automaticamente com expressões booleanas. Uma expressão booleana sempre deve produzir verdadeiro ou falso como resultado final, mas, ao fazer isso, pode ser bastante complexa usando operadores diferentes.

|     Operator    |     Descrição                    |     Example                  |
|-----------------|----------------------------------|------------------------------|
|     &           |     Variante unária retorna o endereço de seu operando. A variante binária   é o AND bit a bit de dois operandos.            |     & expr1   <br>    expr1 & expr2            |
|     \|          |     O operador OR binário. Verdadeiro se um ou ambos os operandos forem   verdadeiros, falso se os dois operandos forem falsos.        |  expr1 \| expr2             |
|     ^           |     O OR bit a bit exclusivo. Retorna true se, e somente se, um dos   operandos for verdadeiro.               |     expr1 ^ expr2            |
|     !           |     Operador de negação lógica unário. Retorna false se o operando for   verdadeiro ou vice-versa.            |     !expr                    |
|     ~           |     O operador de complemento bit a bit.             |     ~expr                    |
|     &&          |     Condicional AND que executa uma operação lógica nos operandos   booleanos. Capaz de lógica de curto-circuito, em que o segundo operando é   avaliado apenas se necessário    |     expr && expr2            |
|     \|\|        |     Condicional  OR que executa um   OR lógico nos operandos booleanos. Avalia apenas o segundo operando, se   necessário.           |     expr1 \|\| expr2         |
|     true        |     Usado como um operador bool para indicar a verdade em uma expressão.                       |     bool success = true;     |
|     false       |     sado como um operador bool para indicar mentira em uma expressão.     |     bool success = false;    |


Você pode combinar esses operadores usando os operadores OR ```(||)```, AND (&&) e OR exclusivo (^). Esses operadores usam um operando esquerdo e um direito, significando a parte esquerda e direita da expressão. O operador OR retorna true quando um dos dois operandos for true. Se ambos forem falsos, retornará falso. Se ambos forem verdadeiros, ele retornará verdadeiro. O código abaixo mostra um exemplo.

```csharp
bool x2 = true;
bool y2 = false;
bool result = x2 || y2;
Console.WriteLine(result); // Displays True
```


Se o tempo de execução perceber que a parte esquerda da sua operação OR é verdadeira, não será necessário avaliar a parte direita da sua expressão. Isso é chamado de curto-circuito. O exemplo abaixo mostra um exemplo.

```csharp
public static void OrShortCircuit()
{
    bool x = true;
    bool result = x || GetY();
}
private static bool GetY()
{
    Console.WriteLine("This method doesn’t get called");
    return true;
}
```

Nesse caso, o método GetY nunca é chamado e a linha não é gravada no console. O operador AND pode ser usado quando as duas partes de uma expressão precisam ser verdadeiras. Se um dos operandos for falso, a expressão inteira será avaliada como falsa. O código a seguir usa o operador AND para verificar se um valor está dentro de um determinado intervalo.

```csharp
int value = 42;
bool result2 = (0 < value) && (value < 100);
```


Nesse caso, não é necessário adicionar parênteses extras ao redor do operando esquerdo e direito, mas isso aumenta a legibilidade do seu código. Assim como no operador OR, o tempo de execução aplica curto-circuito. Além de ser uma otimização de desempenho, você também pode usá-la em seu benefício ao trabalhar com valores nulos. O próximo exemplo, usa o operador AND para verificar se o argumento de entrada não é nulo e para executar um método nele. Se um curto-circuito não fosse usado nessa situação, o código lançaria uma exceção sempre que o parâmetro de entrada fosse nulo.

```csharp
public void Process(string input)
{
    bool result = (input != null) && (input.StartsWith(“v”));
    // Do something with the result
}
```


O operador OR exclusivo (XOR) retorna verdadeiro somente quando exatamente um dos operandos é verdadeiro. Como o operador XOR precisa verificar se exatamente um dos operandos é verdadeiro, ele não aplica curto-circuito. A tabela abaixo fornece as possibilidades para o operador XOR.

|     Left operand    |     Right operand    |     Result    |     a = true E b = false    |
|---------------------|----------------------|---------------|-----------------------------|
|     True            |     True             |     False     |     a ^ a =   False         |
|     True            |     False            |     True      |     a ^ b = True            |
|     False           |     True             |     True      |     b ^ a = True            |
|     False           |     False            |     False     |     b ^ b =   False         |

Para entender o porquê, é necessário que você saiba como o computador faz comparações. Para cada comparação feita, a CPU deve fazer o seguinte:
1.	Busque a instrução e carregue-a na memória.
2.	Incremente o ponteiro de instruções.
3.	Visite a memória para obter o primeiro valor e armazene-o em um registro.
4.	Acesse a memória para o segundo valor e armazene-o em um registro da CPU.
5.	Faça a comparação e armazene o resultado em um registro da CPU.
6.	Coloque a pilha do ponteiro de instruções para voltar ao local em que o código estava sendo executado antes a comparação.
7.	Retorne o valor da comparação para o código.
8.	Continue a execução na próxima instrução.

Para os computadores de hoje com CPUs rápidas, memória rápida, várias técnicas de cache e otimização de hardware, essas pequenas coisas podem parecer irrelevantes, mas um número suficiente delas combinadas pode ajudar a tornar seus programas mais eficientes.

### Tomando decisões

Seu código pode executar tarefas simples sem a necessidade de decisões, mas em algum momento, seu código precisa avaliar uma condição e tomar uma ação apropriada com base no resultado dessa condição. Pode ser o resultado da entrada do usuário. Pode resultar do fato de um disco não estar na unidade ao ler ou gravar arquivos. Pode ser necessário verificar a presença de uma conexão de rede antes de enviar solicitações para um servidor. 

À medida que você segue esses diferentes tipos de decisão a seguir, assegure-se de não apenas entender a sintaxe e como usá-las, mas também de entender por que um seria usado em detrimento de outro. O exame testa seu conhecimento de como implementá-los, mas a compreensão de quando usar uma estrutura de decisão específica pode ser útil em sua carreira como programador.

### A declaração if

A declaração de controle de fluxo mais usada é a declaração if. A instrução if permite executar um trecho de código, dependendo de uma condição específica. A instrução a ser executada é executada apenas se a expressão booleana for avaliada como verdadeira. . O código abaixo mostra um exemplo de uso de if.
```csharp
bool b = true;
if (b) Console.WriteLine(b);
```


Nesse caso, o aplicativo gera "True" porque a condição para a instrução if é verdadeira. Se b for falso, a instrução Console.WriteLine não será executada. É claro que passar um valor codificado para a instrução if não é muito útil. Normalmente, você usaria a instrução if com um valor mais dinâmico que pode mudar durante a execução do aplicativo. Ao trabalhar com instruções de fluxo de programa, é importante conhecer o conceito de um bloco de código, que permite escrever várias instruções em um contexto em que apenas uma única instrução é permitida. Todo o código no bloco é executado com base no resultado da instrução if. Você pode ver um exemplo disso abaixo.
```csharp
bool b = true;
if (b)
{
    int r = 42;
    b = false;
}
```


As variáveis definidas em um bloco de código são acessíveis apenas dentro do bloco de código e ficam fora do escopo no final do bloco. Isso significa que você pode declarar variáveis dentro de um bloco e usá-las dentro do bloco, mas não fora dele. No exempo acima, a variável b é declarada fora do bloco e pode ser acessada no bloco externo e na instrução if. A variável r, no entanto, pode ser acessada apenas na instrução if.

Você também pode executar algum código quando a instrução if for avaliada como falsa. Você pode fazer isso usando um bloco else. A sintaxe geral é assim:

```csharp
bool c = true;
if (b)
    b = true;
else if (c)
    c = true;
else
    b = c = false;
```


Você também pode aninhar instruções if e else. Para facilitar a leitura, é bom delinear seu código corretamente. O código a seguir é perfeitamente legal, mas, à primeira vista, é difícil ver o que o código realmente faz:

```csharp
if (b) b = true; else if (c) c = true; else b = c = false;
```


O compilador otimiza seu código e remove quaisquer chaves e declarações desnecessárias. Em circunstâncias normais, você deve se preocupar mais com a legibilidade do que com o número de linhas que você produz. Os membros da equipe agradecem especialmente quando você escreve um código que não apenas é correto, mas também mais fácil de manter.

### A instrução switch

Você pode usar a instrução switch para simplificar instruções if complexas. Uma instrução switch verifica o valor de seu argumento e, em seguida, procura um rótulo correspondente. O exmplo abaixo mostra o código de uma instrução switch. A condição em uma instrução switch em idiomas anteriores, como C, tinha que ser do tipo int. C# permite comparar qualquer tipo de dados simples, como int, string, float e até mesmo enumerações.

```csharp
void CheckWithSwitch(char input)
{
    switch (input)
    {
        case 'a':
        case 'e':
        case 'i':
        case 'o':
        case 'u':
            {
                Console.WriteLine("Input is a vowel");
                break;
            }
        case 'y':
            {
                Console.WriteLine("Input is sometimes a vowel.");
                break;
            }
        default:
            {
                Console.WriteLine("Input is a consonant");
                break;
            }
    }
}
```


Um switch pode usar uma ou várias seções de switch  que podem conter um ou mais rótulos de switch, mas lembre-se de que nenhuma declaração de dois casos pode incluir o mesmo valor. Se desejar, também é possível adicionar um rótulo padrão usado quando nenhum dos outros rótulos corresponde. O ponto final de uma instrução switch não deve ser alcançável. Você precisa ter uma declaração, como break ou return, que sai explicitamente da instrução switch, ou precisa lançar uma exceção. Isso evita o comportamento fall-through que o C++ possui. Isso possibilita que as seções da opção apareçam em qualquer ordem sem afetar o comportamento. Em vez de cair implicitamente em outro rótulo, você pode usar a instrução goto.

```csharp
int i = 1;
switch (i)
{
    case 1:
        {
            Console.WriteLine("Case 1");
            goto case 2;
        }
    case 2:
        {
            Console.WriteLine("Case 2");
            break;
        }
}
```


### O operador de coalescência nula

O ?? O operador é chamado de operador de coalescência nula. Você pode usá-lo para fornecer um valor padrão para tipos de valor anuláveis ou para tipos de referência. O operador retornará o valor do lado esquerdo se não for nulo; caso contrário, o operando do lado direito. . O código abaixo mostra um exemplo de uso do operador.

```csharp
int? x = null;
int? z = null;
int y = x ?? z ?? -1;
```


Obviamente, você pode conseguir o mesmo com uma instrução if, mas o operador de coalescência nula pode encurtar seu código e melhorar sua legibilidade.

### O operador condicional ternário

O operador condicional (? :) retorna um dos dois valores, dependendo de uma expressão booleana. Se a expressão for verdadeira, o primeiro valor será retornado; caso contrário, o segundo. O código abaixo mostra um exemplo de como o operador pode ser usado para simplificar algum código. Nesse caso, a instrução if pode ser substituída pelo operador condicional.

```csharp
int? valor = null;
if (true)
    valor = 1;
else
    valor = 0;
valor = p ? 1 : 0;
```


### ESTRUTURA REPETIÇÂO/LOOPS

Outro assunto que tem a ver com o fluxo do seu programa é a iteração entre as coleções. As coleções são amplamente usadas em C#, e o idioma oferece construções que você pode usar com elas:
- **for**
- **foreach**
- **while**
- **do while**

### O loop for

Você pode usar um loop for quando precisar percorrer uma coleção até que uma condição específica seja atingida (por exemplo, você atingiu o final de uma coleção). O exmplo abaixo mostra um exemplo no qual você percorre todos os itens em uma matriz.

```csharp
int[] values = { 1, 2, 3, 4, 5, 6 };
for (int index = 0; index < values.Length; index++)
{
    Console.Write(values[index]);
}

```

Como você pode ver, o loop for consiste em três partes diferentes:

```csharp
for (inicial; condition; loop)
```


1.	A parte inicial é executada antes da primeira iteração e declara e inicializa as variáveis do loop.
2.	A condição é avaliada em cada iteração. Quando a condição é igual a false, o loop é encerrado.
3.	A seção de loop é executada durante todas as iterações e normalmente é usada para alterar o contador usado para fazer loop na coleção.

Você pode usar qualquer nome de variável para inicializar um loop for, mas lembre-se do seguinte:
- Você não pode usar palavras-chave para nomes de variáveis.
- A variável declarada não pode ter o mesmo nome que uma variável que você usa para outra finalidade no loop for.
- A variável usada como inicializador pode ser usada dentro do loop for. 
- Você não pode usar essa variável fora do loop for devido ao escopo da variável.

Nenhuma dessas peças é necessária. Você pode usar for (;;) {} como um loop for perfeitamente legal que nunca terminaria. Você também pode usar várias instruções em cada parte do loop for.

```csharp
for (int x = 0, y = values.Length - 1;
((x < values.Length) && (y >= 0));
x++, y--)
{
    Console.Write(values[x]);
    Console.Write(values[y]);
}
```


Também não é necessário permitir que o valor do loop aumente ou diminua com 1. Por exemplo, você pode aumentar o índice com 2 para exibir apenas os números ímpares, como mostra abaixo.

```csharp
for (int index = 0; index < values.Length; index += 2)
{
    Console.Write(values[index]);
}
```


Normalmente, o loop for termina quando a condição se torna falsa, mas você também pode decidir sair manualmente do loop. Você pode fazer isso usando a instrução break ou return quando desejar sair completamente do método. A seguir é mostrado um exemplo da instrução break.
```csharp
for (int index = 0; index < values.Length; index++)
{
    if (values[index] == 4) break;
    Console.Write(values[index]);
}

```

Além de interromper completamente o loop, você também pode instruir o loop for a continuar para o próximo item usando a instrução continue. O exemplo a seguir mostra que o número 4 é ignorado no loop.
```csharp
for (int index = 0; index < values.Length; index++)
{
    if (values[index] == 4) continue;
    Console.Write(values[index]);
}
```


Até agora, você viu apenas o iterador de loop for como contagem. Você pode usar qualquer um dos operadores de incremento C # nesta parte do loop for, o que significa que você pode aumentar ou diminuir (para diminuir em um determinado valor). Os seguintes operadores são aceitos para uso na seção do iterador de loop for:

|     Operador    |     Descrição                     |
|-----------------|-----------------------------------|
|     ++          |     Operador de incremento   em que os valores são incrementados em um.                      |
|     --          |     Operador de decremento   em que os valores são decrementados por um.                        |
|     +=          |     Operador que pode ser   usado com literais para alterar a etapa, como += 2, que aumenta por um valor   de 2 cada vez.    |
|     -=          |     Operador decremento do   operador acima.                                              |
|     *=          |     Operador incremento   por um fator de multiplicação.                                       |
|     /=          |     Operador decréscimo   por um fator de divisão.                                       |

Uma consideração ao criar loops é que seu loop não precisa fazer nada. Um bloco de instruções vazio significa que nenhum código é executado durante o loop. O loop simplesmente itera até que a condição seja verdadeira:

```csharp
// empty for loop
for (int counter = 0; counter >= 10; counter++)
{
    ;
}
```

O C# permite criar também um loop infinito, simplesmente criando o loop for sem nenhum dos valores entre parênteses. Você pode optar por usar um loop infinito em aplicativos em tempo real em que deseja uma pesquisa contínua de entradas ou talvez queira aplicar um teste de estresse a um aplicativo ou servidor. Apenas garanta que você é um meio de sair do loop, que às vezes é simplesmente fechar o aplicativo. Um loop sem escopo de saída, pode bloquear rapidamente um computador consumindo recursos de memória e CPU. Aqui está um exemplo em que não há inicializador, condição ou incremento:

```csharp
// infinite for loop in C#
for (; ; )
{
    ;
}
```


### O loop while e do-while

Outra construção de loop é o loop while. Um loop for nada mais é do que uma maneira conveniente de escrever um loop while que faz a verificação e o incremento do contador. O código abaixo mostra um exemplo. Observe os parênteses extras para restringir o escopo da variável de loop.

```csharp
int[] values = { 1, 2, 3, 4, 5, 6 };
int index = 0;
while (index < values.Length)
{
    Console.Write(values[index]);
    index++;
}
```


Como você pode ver, um loop while verifica uma expressão e é executada enquanto essa expressão for verdadeira. Você deve usar um loop for quando souber o número de iterações com antecedência. Um loop while pode ser usado quando você não sabe o número de iterações.

Se a condição do loop while for falsa, ele não executará o código dentro do loop. Isso é diferente ao usar um loop do-while. Um loop do-while executa pelo menos uma vez, mesmo se a expressão for falsa. O código abaixo mostra um exemplo de uso de um loop do-while.

```csharp
do
{
    Console.WriteLine("Executed once!");
}
while (false);
```


Dentro de um loop while ou do-while, você pode usar as instruções continue e break, assim como no loop for. Pode haver muitos motivos para escolher um do-while over invés do while, mas um cenário típico é quando você espera a entrada do usuário e precisa garantir que a entrada seja recebida no loop em vez de fora do loop. Um exemplo ajuda a demonstrar:

```csharp
char someValue;
do
{
    someValue = (char)Console.Read();
    Console.WriteLine(someValue);
} while (someValue != 'q');
```


### O loop foreach

O loop foreach é usado para iterar sobre uma coleção e automaticamente armazena o item atual em uma variável de loop. O loop foreach monitora onde está a coleção e protege você contra a iteração após o final da coleção.  O C# fornece a instrução foreach para iterar com coleções de itens em que a quantidade não é conhecida no tempo de execução, como alocações dinâmicas com base na entrada do usuário. Por exemplo, você pode criar uma matriz de caracteres a partir dos caracteres individuais de uma sequência de texto inserida por um usuário em tempo de execução. Outras possibilidades podem ser um conjunto de dados criado após o acesso a um banco de dados. Nos dois casos, você não saberá o número de valores no momento em que escreve o código. O código abaico mostra um exemplo de como usar o loop foreach.

```csharp
int[] values = { 1, 2, 3, 4, 5, 6 };
foreach (int i in values)
{
    Console.Write(i);
}
```


Como você pode ver, o loop foreach armazena automaticamente o item atual em uma variável fortemente tipada. Você pode usar as instruções continue e interromper para influenciar o funcionamento do loop foreach. Coleções são tipicamente matrizes, mas também outros objetos .NET que implementaram as interfaces IEnumerable. A variável de loop não pode ser modificada. Você pode fazer modificações no objeto para o qual a variável aponta, mas não pode atribuir um novo valor a ele. O código a seguir mostra essas diferenças.

```csharp
class Person
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
}

static void CannotChangeForeachIterationVariable()
{
    var people = new List<Person>
                {
                new Person() { FirstName ="John", LastName ="Doe"},
                new Person() { FirstName ="Jane", LastName = "Doe"},
                };
    foreach (Person p in people)
    {
        p.LastName = "Changed"; // This is allowed
        //p = new Person(); // This gives a compile error
    }
}
```


Você pode entender esse comportamento quando souber como o foreach realmente funciona. Quando o compilador encontra uma instrução foreach, ele gera algum código em seu nome; foreach é um açúcar sintático que permite escrever um código de maneira agradável. O exemplo abaixo mostra o que está acontecendo.

```csharp
var people = new List<Person>{
            new Person() { FirstName ="John", LastName ="Doe"},
            new Person() { FirstName ="Jane", LastName = "Doe"}};

List<Person>.Enumerator e = people.GetEnumerator();
try
{
    Person v;
    while (e.MoveNext())
    {
        v = e.Current;
    }
}
finally
{
    System.IDisposable d = e as System.IDisposable;
    if (d != null) d.Dispose();
}
```


Se você alterar o valor de e.Current para outra coisa, o padrão do iterador não pode determinar o que fazer quando o e.MoveNext é chamado. É por isso que não é permitido alterar o valor da variável de iteração em uma instrução foreach.

### ESTRUTURA SALTOS/JUMPS

Outro tipo de declaração que pode ser usada para influenciar o fluxo do programa é uma declaração jump. As instruções de salto permitem que os controles do programa se movam de um ponto para outro em qualquer local específico durante a execução de um programa. Abaixo estão as instruções de salto que podemos usar em C#:
- **Goto**
- **Break**
- **Continue**
- **Return**
- **Throw**

### Instrução Goto

Uma instrução goto é uma instrução jump que transfere seus controles para uma instrução rotulada. A instrução goto requer que o rótulo identifique o local para onde o controle irá. Um rótulo é qualquer identificador válido e deve ser seguido por dois pontos. O rótulo é colocado antes da declaração para onde o controle deve ser transferido. Se o rótulo não puder ser encontrado ou não estiver dentro do escopo da instrução goto, ocorrerá um erro do compilador. O código a seguir mostra um exemplo de uso de goto e um rótulo.

```csharp
int x = 3;
if (x == 3) goto customLabel;
x++;
customLabel:
Console.WriteLine();
Console.WriteLine(x);
```


Você não pode pular para um rótulo que não está no escopo. Isso significa que você não pode transferir o controle para outro bloco de código que está fora do seu bloco atual. O compilador também garante que quaisquer blocos finally que intervenham sejam executados.

### Instrução Break

Break é uma palavra-chave que também é uma instrução de salto, que finaliza o fluxo do programa em loop ou na instrução switch (ou seja, ignora o bloco atual e passa para o bloco ou código externo, se houver).

```csharp
int[] numbers = new int[] { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
for (int i = 0; i < 10; i++)
{
    if (numbers[i] == 3)
    {
        break;
    }
    Console.Write(numbers[i]);
}
Console.WriteLine("End of Loop");
Console.ReadLine();

```

Quando o snippet de código acima for executado, a saída será "End of Loop". Vamos entender como. Quando uma condição if escrita dentro do loop for satisfeita, a palavra-chave break será executada. Ele finaliza a iteração restante do loop e pula o controle para fora do loop e começará a executar o código gravado fora do loop, ou seja, "Console.WriteLine (" End of Loop ");"

### Instrução Continue

A instrução Continue também é uma instrução de salto, que ignora a iteração atual e move o controle para a próxima iteração do loop. Continuar é uma palavra-chave, o mesmo que quebra, mas com o comportamento acima mencionado

```csharp
int[] numbers = new int[] { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
for (int i = 0; i < 10; i++)
{
    if (numbers[i] == 5)
    {
        continue;
    }
    Console.Write(numbers[i]);
}
Console.WriteLine("End of Loop");
```


Neste exemplo, o loop for funcionará normalmente como funciona, mas quando os números de valor [i] se tornarem 5, ele ignorará a iteração, o que significa que interromperá a execução da iteração atual e passará para a próxima iteração.

### Instrução Return 

Return também é uma instrução de salto, que retorna o controle do programa para o método de chamada. Ele retorna um valor ou nada, dependendo da natureza do método (ou seja, tipo de retorno do método). Return também é uma palavra-chave com o comportamento acima mencionado.

```csharp
static int getAge()
{
    return 20;
}

Console.WriteLine("Welcome to Exam 70-483 Certification");
int age = getAge();
Console.WriteLine("Age is: " + age);
```


Neste exemplo, o método getAge () é um tipo de int, portanto, o método retorna o valor do tipo int e o controle automaticamente vai para onde está chamando, ou seja, int age = getAge () no método principal. Portanto, o valor retornado pelo método getAge é armazenado na variável "age".

```csharp
static void Main(string[] args)
{
    Console.WriteLine("Welcome to Exam 70-483 Certification");
    return;
    Console.WriteLine("This Statement will never executed!");
    Console.ReadLine();
}
```


No segundo exemplo acima, o método retornou o tipo void, o que não significa nada, portanto, não é necessário retornar valor. Nesse caso, usamos a instrução "return" sem um valor, o que ajuda a pular as instruções restantes do método e saltar o controle de volta para onde o método foi chamado.

Se a instrução return for usada no bloco try/catch e este try/catch finalmente bloquear, então o bloco finalmente será executado nessa condição também e após o controle retornar ao método de chamada. Código após a declaração de retorno está inacessível. Portanto, é aconselhável usar a declaração de retorno dentro do bloco if-else, se estivermos dispostos a pular a declaração restante do método somente quando uma determinada condição for atendida. Caso contrário, execute o método completo.

As instruções jump, como break e continue, podem ser usadas em algumas situações. Se possível, você deve evitá-los. Ao refatorar seu código, você pode removê-lo a maior parte do tempo e isso melhora a legibilidade do seu código. A declaração goto é ainda pior. É considerado uma má prática. Embora o C# restrinja a maneira como o operador goto se comporta, como uma diretriz, você deve evitar o uso de goto. Uma área em que o goto é usado está no código gerado, como o código que o compilador gera quando você usa o novo recurso de async/await no C# 5.

**Sumário**
- Expressões booleanas podem usar vários operadores: ==, !=, <, >, <=, >=, !. Esses operadores podem ser combinados usando AND (&&), OR ```(||)``` e XOR (^).
- Você pode usar a instrução if-else para executar o código, dependendo de uma condição específica.
- A instrução switch pode ser usada ao combinar um valor com algumas opções.
- O loop for pode ser usado ao iterar sobre uma coleção em que você conhece o número de iterações antecipadamente.
- Um loop while pode ser usado para executar algum código enquanto uma condição é verdadeira; do-while deve ser usado quando o código deve ser executado pelo menos uma vez.
- o foreach pode ser usado para iterar sobre coleções.
- Instruções jump como break, goto e continue podem ser usadas para transferir o controle para outra linha do programa.

## Criar e implementar eventos e retornos de chamada 
- **Criar EventHandlers; assinar e cancelar assinatura de eventos (+= e =+); usar tipos delegados integrados (Func e Action) para criar eventos; criar delegados; expressões lambda (=>); métodos anônimos (delegate...)**

Em qualquer linguagem moderna, o desenvolvimento orientado a eventos é usado para estruturar um programa em torno de vários eventos. Esses eventos executam uma certa funcionalidade quando uma determinada condição satisfaz, por exemplo, feche o aplicativo quando um usuário clicar no botão "Sair". Ou desligue o sistema quando a temperatura do calor aumentar, etc. 

Um evento pode ser usado para fornecer notificações. Você pode se inscrever em um evento se estiver interessado nessas notificações. Você também pode criar seus próprios eventos e aumentá-los para fornecer notificações quando algo interessante acontecer. O .NET Framework oferece tipos internos que você pode usar para criar eventos. Usando delegados, expressões lambda e métodos anônimos, você pode criar e usar eventos de maneira confortável.

### DELEGATES

Um delegate é um tipo que representa referências aos métodos com lista de parâmetros e tipo de retorno específicos. Um delegate é um tipo que encapsula com segurança um método, semelhante a um ponteiro de função em C e C++. No entanto, ao contrário dos ponteiros de função de C, delegates são orientados a objeto, fortemente tipados e seguros. Ao instanciar um delegate, você pode associar sua instância a qualquer método com assinatura e tipo de retorno compatíveis. Você pode invocar (ou chamar) o método através da instância do delegate.

Delegates são usados para passar métodos como argumentos a outros métodos. Os manipuladores de eventos nada mais são do que métodos chamados por meio de delegates. Ao criar um método personalizado, uma classe como um controle do Windows poderá chamá-lo quando um determinado evento ocorrer. 

|     Versão             |     Sintaxe          |
|------------------------|----------------------|
|     C# 1.0          |     Introdução dos   delegates       |
|     C# 2.0     |     Oferece uma   maneira mais simple   |
|     C# 2.0 e versões   posteriores   |    Declarados e   instanciados com método anônimo      |
|     C# 3.0 e versões   posteriores   |    Declarados e   instanciados com expressão lambda    |

```csharp
static void Notify(string name)
{
    Console.WriteLine($"Notification received for: {name}");
}

delegate void _delegado(string str);

static void Main(string[] args)
{
    // No C# 1.0 e versões posteriores
    _delegado del1 = new _delegado(Notify);

    //O C# 2.0 oferece uma maneira mais simples 
    _delegado del2 = Notify;

    //No C# 2.0 e versões posteriores, com método anônimo 
    _delegado del3 = delegate (string name)
    {
        Console.WriteLine($"Notification received for: {name}");
    };

    // No C# 3.0 e versões posteriores, com expressão lambda, 
    _delegado del4 = name =>  { Console.WriteLine($"Notification received for: {name}"); };
}

```

Qualquer método de qualquer classe ou struct acessível que corresponda ao tipo delegate pode ser atribuído ao delegate. O método pode ser estático ou de instância. Isso possibilita alterar via programação chamadas de método e também conectar novo código a classes existentes.

Os delegates possuem as seguintes propriedades:
- São semelhantes a ponteiros de função do C++, mas delegates são totalmente orientados a objeto e, ao contrário dos ponteiros de C++ para funções de membro, os delegados encapsulam uma instância do objeto e um método.
- Permitem que métodos sejam passados como parâmetros.
- Podem ser usados para definir métodos de retorno de chamada.
- Podem ser encadeados juntos; por exemplo, vários métodos podem ser chamados um único evento.
- Os métodos não precisam corresponder ao tipo delegado exatamente.
- O C# versão 2.0 introduziu o conceito de métodos anônimos que permitem que blocos de código sejam passados como parâmetros em vez de um método definido separadamente. 
- O C# 3.0 introduziu expressões lambda como uma maneira mais concisa de escrever blocos de código embutidos. Os métodos anônimos e as expressões lambda (em determinados contextos) são compilados para tipos delegados. Juntos, esses recursos são agora conhecidos como funções anônimas. 

Um objeto delegate é normalmente construído fornecendo-se o nome do método que o delegate encapsulará ou como uma função anônima. Quando um delegado é instanciado, uma chamada de método feita ao delegate será passada pelo delegate para esse método. Os parâmetros passados para o delegate pelo chamador são passados para o método e o valor de retorno, se houver, do método é retornado ao chamador pelo delegate. Isso é conhecido como invocar o delegate. Um delegate instanciado pode ser invocado como se fosse o método encapsulado em si. Por exemplo:

```csharp
delegate void del_invoca(string str);

static void Main(string[] args)
{
    // Instantiate the delegate.
    del_invoca handler = DelegateMethod;

    // Call the delegate.
    handler("Hello World");
}

// Create a method for a delegate.
public static void DelegateMethod(string message)
{
    Console.WriteLine(message);
}
```


O delegado também pode ser chamado usando o método .invoke. Veja o seguinte trecho de código.

```csharp
handler.Invoke("Ali Asad");
```


Tipos de delegate são derivados da classe Delegate do .NET Framework. Tipos de delegate são lacrados – não podem ser derivados de – e não é possível derivar classes personalizadas de Delegate. Você pode armazenar valores delegados em variáveis, assim como qualquer outro tipo de valor. A única questão confusa é que os valores sendo manipuladas são referências a métodos, e não a algum tipo de dado mais concreto, como um int ou string. Por exemplo, você pode declarar que uma única variável é do tipo delegado; você pode criar uma estrutura que possua propriedades ou campos de um tipo de delegado; e você pode criar uma matriz de variáveis de um tipo de delegado. Você pode até criar uma lista de valores do tipo. Por exemplo, o código a seguir cria uma lista que pode conter referências a métodos que correspondem ao tipo FunctionDelegate.

```csharp
public delegate int del_Calculate(int x, int y);
List<del_Calculate> function = new List<del_Calculate>();
```


### Delegate as a Callback

Como o delegate instanciado é um objeto, ele pode ser passado como um parâmetro ou atribuído a uma propriedade. Isso permite que um método aceite um delegate como um parâmetro e chame o delegate posteriormente. Isso é conhecido como um retorno de chamada assíncrono (Callback) e é um método comum de notificação de um chamador quando um processo longo for concluído. 

Quando um delegate é usado dessa maneira, o código que usa o delegate não precisa de conhecimento algum da implementação do método que está sendo usado. A funcionalidade é semelhante ao encapsulamento que as interfaces fornecem.

Outro uso comum de chamadas de retorno é definir um método de comparação personalizada e passar esse delegate para um método de classificação. Ele permite que o código do chamador se torne parte do algoritmo de classificação. O método de exemplo a seguir usa um delegate como um parâmetro:	

```csharp
public delegate void del_invoca(string message);

// Create a method for a delegate. 
public static void DelegateMethod(string message)
{
    Console.WriteLine(message);
}

static public void MethodWithCallback(int param1, int param2, del_invoca callback)
{
    callback("The number is: " + (param1 + param2).ToString());
}
```


Em seguida, você pode passar o delegado criado acima para esse método e receber a seguinte saída para o console:

```csharp
static void Main(string[] args)
{
    del_invoca handler = DelegateMethod;
    MethodWithCallback(1, 2, handler); //The number is: 3
}
```


Usando o delegate como uma abstração, MethodWithCallback não precisa chamar o console diretamente — ele não precisa ser criado com um console em mente. O que MethodWithCallback faz é simplesmente preparar uma cadeia de caracteres e passá-la para outro método. Isso é especialmente poderoso, uma vez que um método delegado pode usar qualquer número de parâmetros.

### Multicast('+' || '-='ou'-' || '-=').

Quando um delegate é construído para encapsular um método de instância, o delegate faz referência à instância e ao método. Um delegate não tem conhecimento do tipo de instância além do método que ele encapsula, de modo que um delegate pode se referir a qualquer tipo de objeto desde que haja um método nesse objeto que corresponda à assinatura do delegate. 

Quando um delegate é construído para encapsular um método estático, ele só faz referência ao método. Considere as seguintes classe MethodInstance:

```csharp
public class MethodInstance
{
    public void Method_01(string message)
    {
        Console.WriteLine("Instance Método 01: " + message);
    }
    public void Method_02(string message)
    {
        Console.WriteLine("Instance Método 02: " + message);
    }
}
```


Com o método estático StaticMethod mostrado abaixo, temos três métodos diferentes que podem ser encapsulados por uma mesma instância delegate del_assign.

```csharp
delegate void del_assign(string str);

static void Main(string[] args)
{
    var met_instance = new MethodInstance();

    //Both types of assignment are valid.
    del_assign del_01 = met_instance.Method_01;
    del_assign del_02 = met_instance.Method_02;
    del_assign del_03 = StaticMethod;

    del_assign allMethodsDelegate = del_01 + del_02;
    allMethodsDelegate += del_03;

    allMethodsDelegate("MultiCast");

    int invocationCount = del_01.GetInvocationList().GetLength(0);
    Console.WriteLine("Métodos em del_01: " + invocationCount);
    int allinvocationCount = allMethodsDelegate.GetInvocationList().GetLength(0);
    Console.WriteLine("Métodos em allinvocationCount: " + allinvocationCount);
}

public static void StaticMethod(string message)
{
    Console.WriteLine("Método estático: " + message);
}
```


Um delegate pode chamar mais de um método quando invocado. Isso é chamado de multicast. Para adicionar um método extra à lista de métodos do delegate basta adicionar os operadores de adição (+) ou de atribuição de adição (+=). Nesse ponto, allMethodsDelegate contém três métodos em sua lista de invocação — Method_01, Method_02 e StaticMethod. Os três delegates originais, del_01, del_02 e del_03, permanecem inalterados. Quando allMethodsDelegate é invocado, os três métodos são chamados na ordem. Se o delegate usar parâmetros de referência, a referência será passada em sequência para cada um dos três métodos por vez, e quaisquer alterações em um método serão visíveis no próximo método. 


```csharp
allMethodsDelegate("MultiCast");
```

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/multicast.png" alt="Image" width="500px" />
</p>



Se o delegate tiver um valor de retorno e/ou parâmetros de saída, ele retornará o valor de retorno e os parâmetros do último método invocado.

```csharp
public static int SubtractRetorno(int a, int b)
{
    var subtrai = a - b;
    return subtrai;
}

delegate int del_operacoes_retorno(int x, int y);

static void Main(string[] args)
{
    //Poderia voltar um retorno; delegate int 
    del_operacoes_retorno subt = SubtractRetorno;

    var resultado = subt(4, 5);
    Console.WriteLine("SubtraiNumbers: " + resultado); // SubtraiNumbers: -1

    resultado = subt(10, 5);
    resultado = subt(1, 100);
    Console.WriteLine("SubtraiNumbers: " + resultado); // SubtraiNumbers: -99

    Console.ReadKey();
}
```


Se você definir uma variável delegate igual a um método estático, ficará claro o que acontece quando você invoca o método da variável. Há apenas um método compartilhado por todas as instâncias da classe que a define, portanto esse é o método chamado. Se você definir uma variável delegate igual a um método de instância, os resultados serão um pouco mais confusos. Quando você invoca o método da variável, ele é executado na instância em que você usou para definir o valor da variável. Como no exemplo abaixo:

```csharp
public class MethodInstance
{
    public delegate void GetStringDelegate();
    public static void StaticMethod_01()
    {
        Console.WriteLine("Static Método");
    }
    public void InstanceMethod_02()
    {
        Console.WriteLine("Instance Método Name:" + Name);
    }

    // Variables to hold GetStringDelegates.
    public GetStringDelegate StaticMethod;
    public GetStringDelegate InstanceMethod;
    public GetStringDelegate PrintMethods;
}

MethodInstance alice = new MethodInstance() { Name = "Alice" };
MethodInstance bob = new MethodInstance() { Name = "Bob" };

//Static e Intance methods
alice.StaticMethod = MethodInstance.StaticMethod_01;
alice.InstanceMethod = alice.InstanceMethod_02;
bob.StaticMethod = MethodInstance.StaticMethod_01;
bob.InstanceMethod = alice.InstanceMethod_02;

bob.PrintMethods = alice.StaticMethod + alice.InstanceMethod;
bob.PrintMethods += bob.StaticMethod + bob.InstanceMethod;
bob.PrintMethods += bob.InstanceMethod;

bob.PrintMethods();
 
```

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/printmethods.png" alt="Image" width="500px" />
</p>


Esse código cria dois objetos chamados alice e bob. A variável InstanceMethod do objeto bob se refere à método InstanceMethod  da instância de Alice, portanto também retorna "Alice".

Quando algum dos métodos gerar uma exceção que não foi detectada dentro do método, essa exceção será passada ao chamador do delegate e nenhum método subsequente na lista de invocação será chamado. Para remover um método da lista de invocação, use os operadores de atribuição de subtração ou subtração (- ou -=). Por exemplo:

```csharp
allMethodsDelegate += del_04;
//remove Method1
allMethodsDelegate -= del_04;

// copy AllMethodsDelegate while removing d2
del_assign oneMethodDelegate = allMethodsDelegate - del_04;
```


Como os tipos de delegates são derivados de System.Delegate, os métodos e as propriedades definidos por essa classe podem ser chamados no delegate. Por exemplo, para localizar o número de métodos na lista de invocação do delegado, é possível escrever:

```csharp
int allinvocationCount = allMethodsDelegate.GetInvocationList().GetLength(0);
Console.WriteLine("Métodos em allinvocationCount: " + allinvocationCount);

```

Delegates com mais de um método em sua lista de invocação derivam de MulticastDelegate, que é uma subclasse de System.Delegate. O código acima funciona em ambos os casos, pois as classes oferecem suporte à GetInvocationList. É possível também fazer um loop sobre cada método usando o método GetInvocationList.

```csharp
foreach (delegateName item in del.GetInvocationList())
{
    //invoke each method, and display return value
    Console.WriteLine(item());
}
```


Delegates multicast são amplamente usados na manipulação de eventos. Objetos de origem do evento enviam notificações de eventos aos objetos de destinatário que se registraram para receber esse evento. Para se registrar para um evento, o destinatário cria um método projetado para lidar com o evento, em seguida, cria um delegate para esse método e passa o delegate para a origem do evento. A origem chama o delegate quando o evento ocorre. O delegate chama então o método de manipulação de eventos no destinatário, fornecendo os dados do evento. O tipo de delegate de um determinado evento é definido pela origem do evento. 

A comparação de delegates de dois tipos diferentes atribuídos no tempo de compilação resultará em um erro de compilação. Se as instâncias de delegate forem estaticamente do tipo System.Delegate, então a comparação será permitida, mas retornará false no tempo de execução. Por exemplo:

```csharp
delegate void Delegate1();
delegate void Delegate2();

static void CompareDelegates(Delegate1 d, Delegate2 e, System.Delegate f)
{
    // Compile-time error. Se não colocar o Cast
    Console.WriteLine(d == (System.Delegate)e); //False

    // OK at compile-time. False if the run-time type of f 
    // is not the same as that of d.
    Console.WriteLine(e == f);  //True
}

Delegate1 del01 = StaticMethod;
Delegate2 del02 = StaticMethod;
CompareDelegates(del01, del02, del02);
```
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/comparedelegates.png" alt="Image" width="100%" />
</p>


### Covariância e contravariância

Com variância nos delegates, o método não precisa corresponder ao tipo de delegado. Como a variância fornece um grau de flexibilidade ao combinar um tipo de delegado com a assinatura do método, podemos usar a variância das duas maneiras a seguir.
1.	**Covariância**: A covariância é aplicada no tipo de retorno de um método. A covariância torna possível que um método tenha um tipo de retorno mais derivado do que o definido no delegado
2.	**Contravariância**: A contravariância é aplicada ao tipo de parâmetro de um método. A contravariância permite um método que possui tipos de parâmetros menos derivados do que aqueles no tipo de delegado.

No C#, a covariância e a contravariância habilitam a conversão de referência implícita para tipos de matriz, tipos de delegados e argumentos de tipo genérico. A covariância preserva a compatibilidade de atribuição, e a contravariância reverte. O código a seguir demonstra a compatibilidade da atribuição entre tipos:

```csharp
string str = "teste";
object obj = str;
Console.WriteLine("obj=" + obj); //obj = teste
Console.WriteLine("str=" + str); //str = teste

IEnumerable<string> strings = new List<string>();
IEnumerable<object> objetos = strings;
// strings=System.Collections.Generic.List`1[System.String]
Console.WriteLine("strings=" + strings.GetType());
// objetos = System.Collections.Generic.List`1[System.String].
Console.WriteLine("objetos=" + objetos.GetType());
```


Um objeto de um tipo mais derivado (string) é atribuído a um objeto de um tipo menos derivado (object). A compatibilidade da atribuição é preservada. Um exemplo de contravariância pode ser visto abaixo.

```csharp
static void SetObject(object obj) { }

Action<object> actObject = SetObject;
Action<string> actString = actObject;
// actObject = System.Action`1[System.Object]
Console.WriteLine("actObject=" + actObject.GetType()); 
// actString = System.Action`1[System.Object]
Console.WriteLine("actString=" + actString.GetType()); 
```


Aqui, um objeto que é instanciado com um argumento de tipo menos derivado é atribuído a um objeto instanciado com um argumento de tipo mais derivado. A compatibilidade da atribuição é revertida

A covariância para matrizes permite a conversão implícita de uma matriz de um tipo mais derivado para uma matriz de um tipo menos derivado. Mas essa operação não é fortemente tipada, conforme mostrado no exemplo de código a seguir.

```csharp
object[] array = new String[10];
// The following statement produces a run-time exception.  
array[0] = 10;
```

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/followingstatement.png" alt="Image" width="100%" />
</p>


 
O exemplo de covariança abaixo mostra a utlização de classes do System.IO e uso de um delegate não genéricos.

```csharp
public delegate TextWriter CovarianceDel();

static void Main(string[] args)
{
    CovarianceDel del;
    del = MethodStream;
    del = MethodString;
}

public static StreamWriter MethodStream() { return null; }
public static StringWriter MethodString() { return null; }
```


Como o StreamWriter e o StringWriter herdam do TextWriter, você pode usar o delegate CovarianceDel com os dois métodos. Um exemplo de contravariância pode ser visto abaixo.

```csharp
public delegate void ContravarianceDel(StreamWriter tw);

static void Main(string[] args)
{
    ContravarianceDel del = DoSomething;
}

static void  DoSomething(TextWriter tw) { }
```


Como o método DoSomething pode funcionar com um TextWriter, certamente também pode funcionar com um StreamWriter. Por causa da contravariância, você pode chamar o delegado e passar uma instância do StreamWriter para o método DoSomething. A seguir um exemplo de covariância e contravariância para um hierarquia de classes e delegados não genéricos.


```csharp
class Parent { }
class Child : Parent { }
delegate Parent CovarianceHandle();
delegate void ContravarianceHandle(Child c);

static void Main(string[] args)
{
    CovarianceHandle covarianca = CovarianceMethod;
    covarianca();

    ContravarianceHandle contra_varianca = ContravarianceMethod;
    Child child = new Child();
    contra_varianca(child);
           
    Console.ReadKey();
}

static Child CovarianceMethod()
{
    Console.WriteLine("Covariance Method");
    return new Child();
}

static void ContravarianceMethod(Parent p)
{
    Child ch = p as Child;
    Console.WriteLine("Contravariance Method");
}
```


No .NET Framework 4 ou mais recente, o C# dá suporte à covariância e á contravariância em interfaces e delegados genéricos e permite a conversão implícita de parâmetros de tipo genérico. Uma interface ou delegado genérico será chamado variante se seus parâmetros genéricos forem declarados covariantes ou contravariantes. O C# permite que você crie suas próprias interfaces variantes e delegados. 

O exemplo a seguir ilustra os benefícios do suporte à covariância nos delegados genéricos Func. O método FindByTitle assume um parâmetro do tipo String e retorna um objeto do tipo Employee. No entanto, você pode atribuir esse método ao delegado ```Func<String, Person>``` porque Employee herda Person.


```csharp
// Hierarquia simples de classes.
public class Person { }
public class Employee : Person { }

static Employee FindByTitle(String title)
{
    // This is a stub for a method that returns  
    // an employee that has the specified title.  
    return new Employee();
}

static void Func_Covarianca()
{
    // Crie uma instância do delegado sem usar variação.
    Func<String, Employee> findEmployee = FindByTitle;

    // O delegado espera que um método retorne Person,
    // mas você pode atribuir a ele um método que retorne Employee.
    Func<String, Person> findPerson = FindByTitle;

    // Você também pode atribuir um delegado retorna um tipo mais derivado
    // para um delegado que retorna um tipo menos derivado.
    findPerson = findEmployee;
}
```


O exemplo a seguir ilustra os benefícios do suporte à contravariância nos delegados genéricos Action. O método AddToContacts assume um parâmetro do tipo Person. No entanto, você pode atribuir esse método ao delegado ```Action<Employee>``` porque Employee herda Person.


```csharp
// Hierarquia simples de classes.
public class Person { }
public class Employee : Person { }

static void AddToContacts(Person person)
{
    // This method adds a Person object  
    // to a contact list.  
}

static void Action_Contravarianca()
{
    // Crie uma instância do delegado sem usar variação.
    Action<Person> addPersonToContacts = AddToContacts;

    // O delegado da ação espera
    // um método que possui um parâmetro Employee,
    // mas você pode atribuir a ele um método que possui um parâmetro Person
    // porque Employee deriva de Person.
    Action<Employee> addEmployeeToContacts = AddToContacts;

    // Você também pode atribuir um delegado
    // que aceita um parâmetro menos derivado para um delegado
    // que aceita um parâmetro mais derivado.
    addEmployeeToContacts = addPersonToContacts;
}
```



### Método Anônimo

Um método anônimo é um método sem nome. Estes são métodos que são definidos com uma palavra-chave delegate. Um método anônimo não possui um tipo de retorno em sua assinatura. Seu tipo de retorno depende do tipo de variável delegate que mantém sua referência.


```csharp
//Anonymous method that doesn't return value
Action act = delegate ()
{
    Console.WriteLine("Inside Anonymous method");
};
//Anonymous method that does return value
Func<int, int> func = delegate (int num)
{
    Console.Write("Inside Func: ");
    return (num * 2);
};
act();
Console.WriteLine(func(4)); // Inside Func: 8

```

Abaixo um exemplo de como passar um método anônimo como argumento de método. 


```csharp
static void Main(string[] args)
{
    TestAnonymous(delegate () 
    {
        Console.WriteLine("Pass anonymous method in method's perameter");
    });
}

public static void TestAnonymous(Action act)
{
    act();
}

```

O código a seguir armazena um método anônimo em uma variável de um tipo de delegado.


```csharp
private static Func<float, float> Function = delegate (float x) { return x * x; };

var resultado = Function(Convert.ToSingle(4.3));
Console.WriteLine("Quadrado:" + resultado ); // Quadrado:18,49

```

Esse código declara uma variável denominada Function do tipo definido pelo delegado interno do Func que usa float como parâmetro e retorna um float. Ele define a variável Function igual a um método que retorna seu parâmetro ao quadrado. O programa não pode se referir a esse método pelo nome porque é anônimo, mas pode usar a variável Function para invocar o método

A linha de código anterior mostra como você pode fazer uma variável delegada se referir a um método anônimo. Dois outros lugares em que os programadores costumam usar métodos anônimos estão definindo manipuladores de eventos simples e executando tarefas simples em threads separados. O código a seguir adiciona um manipulador de eventos ao evento Paint de um formulário


```csharp
public Form1()
{
    InitializeComponent();

    this.Paint += delegate (object obj, PaintEventArgs args)
    {
        args.Graphics.DrawEllipse(Pens.Red, 10, 10, 200, 100);
    };
}
```


Quando o formulário recebe um evento Paint, o método anônimo desenha uma elipse vermelha. O código a seguir executa um método anônimo em um thread separado:

```csharp
Thread thread = new Thread(delegate ()
{
    Console.WriteLine("Hello World");
});

Thread.Sleep(3000);
thread.Start();
```


Esse código cria um novo objeto Thread, passando uma referência ao método anônimo. Quando o Thread é iniciado, ele executa esse método, neste caso exibindo uma mensagem.

### Expressão Lambda

A expressão lambda é uma versão melhor da implementação do método anônimo. Para criar uma expressão lambda, especificamos parâmetros de entrada (se houver) no lado esquerdo do operador lambda => e colocamos o bloco de expressão ou instrução no outro lado.

Os exemplos aqui armazenam expressões lambda em variáveis delegadas porque são fáceis de descrever dessa maneira. Em muitos aplicativos, as expressões lambda são adicionadas à lista de manipuladores de eventos, passadas para métodos que tomam delegados como parâmetros ou são usados em expressões LINQ. 

```csharp
//Lambda Expression that doesn't return value
Action act = () =>
{
    Console.WriteLine("Inside Lambda Expression");
};
//Lambda Expression that does have return value
Func<int, int> func = (int num) =>
{
    Console.Write("Inside Func: ");
    return (num * 2);
};
act();
Console.WriteLine(func(4)); // Inside Func: 8
```


Se o corpo de um método anônimo contiver apenas uma única declaração, mencione os chavetas "{}" e uma palavra-chave de retorno com o valor retornado é opcional. Veja o seguinte snippet de código


```csharp
//Lambda Expression that doesn't return value
Action actinline = () => Console.WriteLine("Hello World");
//Lambda Expression that does have return value
Func<int, int> funcinline = (int num) => num * 2;
actinline();
Console.WriteLine(funcinline(4));
```


A expressão lambda também oferece a capacidade de não especificar um tipo de parâmetro. Seu tipo de parâmetro dependerá do tipo de parâmetro do tipo delegado que mantém sua referência. Veja o seguinte trecho de código.


```csharp
//type of name will be string
Action<string> actName = (name) => Console.WriteLine(name);
//for single parameter, we can neglect () paranthese
Action<string> actName2 = name => Console.WriteLine(name);
Func<int, int> mul = x => x * 2;
actName("Hello");
actName2("World");
Console.WriteLine(mul(4)); // 8
```


Passar expressão lambda em um parâmetro de método


```csharp
static void TestLambda(Action act)
{
    Console.WriteLine("Test Lambda Method");
    act();
}

TestLambda(() => Console.WriteLine("Inside Lambda"));
```


Basicamente, você pode usar a palavra-chave async para indicar que um método pode ser executado de forma assíncrona. Você pode usar a palavra-chave wait para fazer com que um trecho de código chame um método assíncrono e aguarde o retorno. Geralmente, um método assíncrono é nomeado, mas você pode usar a palavra-chave async para tornar as expressões lambda assíncronas também.


```csharp
private int Trials = 0;

public Form1()
{
    InitializeComponent();

    button1.Click += async (button, buttonArgs) =>
    {
        int trial = ++Trials;
        label1.Text = "Running trial " + trial.ToString() + "...";
        await DoSomethingAsync();
        label1.Text = "Done with trial " + trial.ToString();
    };
}

// Do something time consuming.
async Task DoSomethingAsync()
{
    // In this example, just waste some time. 
    await Task.Delay(5000);
}
```


### DELEGATES GENÉRICOS INTERNOS

O C# 3.0 inclui Func, Action e Predicate, que são delegates genéricos internos no namespace System. Esses tipos internos fornecem uma notação abreviada que praticamente elimina a necessidade de declarar a todo momento um delegate

### Func

O Func possui de zero a 16 parâmetros de entrada e um parâmetro de saída. O último parâmetro é considerado como um parâmetro de saída.Um delegate Func com dois parâmetros de entrada e um parâmetro de saída será representado como abaixo.


```csharp
// Hierarquia simples de classes.
public class Person { }
public class Employee : Person { }

public delegate TResult del_func<in T1, in T2, out TResult>(T1 arg1, T2 arg2);

private static int PersonParameter2(Employee employ, Person person) { return 10; }

del_func<Employee, Person, int> del_03 = PersonParameter2;
```
- Func é um delegate interno no namespace System.
- O Func deve retornar um valor. = delegate
- O Func pode ter de zero a 16 parâmetros de entrada.
- O Func não permite parâmetros ref e out.
- O Func pode ser usado com um método anônimo ou expressão lambda.

```csharp
static void Main(string[] args)
{
    Func<int, int, int> subtrai_func = SubtraiNumbers;

    var resultado = subtrai_func(10, 5);
    Console.WriteLine("Func SubtraiNumbers: " + resultado);
}

public static int SubtraiNumbers(int a, int b)
{
    var subtrai = a - b;
    return subtrai;
}
```

O delegate Func deve incluir um parâmetro out para resultado. Por exemplo, o seguinte método anônimo ao delegate Func não possui nenhum parâmetro de entrada, ele inclui apenas um parâmetro de saída.


```csharp
Func<int> getRandomNumber = delegate ()
{
    Random rnd = new Random();
    var numero = rnd.Next(1, 100);
    return numero;
};                            };

Console.WriteLine("Func Anonima Random de 100: " + getRandomNumber());
```

O delegate Func também pode ser usado com uma expressão lambda, como mostrado abaixo:

```csharp
getRandomNumber = () => new Random().Next(1, 100);
Func<int, int, int> Sum = (x, y) => x + y;

Console.WriteLine("Func Lambda Random de 100: " + getRandomNumber());
Console.WriteLine("Func Lambda Soma: " + Sum(5, 300));
```

Exemplos de declaração de um delegado Func:


```csharp
public Func<string, bool> OnChangeFunc;
public Func<string, bool> OnChangeFunc2 { get; set; }
public Func<string, bool> OnChangeFunc = delegate (string str) { return true; };
```


### Action

O delegado Action genérico representa um método que retorna nulo. Versões diferentes do Action levam entre 0 e 18 parâmetros de entrada. O código a seguir mostra a definição do delegado Action que usa dois parâmetros:

```csharp
// Hierarquia simples de classes.
public class Person { }
public class Employee : Person { }

public delegate void del_action<in T1, in T2>(T1 arg1, T2 arg2);

private static void PersonParameter2(Employee employ, Person person) { }

del_action<Employee, Person> del_03 = PersonParameter2;
```

A palavra-chave “in” da lista de parâmetros genéricos indica que os parâmetros dos tipos T1 e T2 são contravariantes. A menos que você precise definir um delegado com mais de 18 parâmetros, você pode usar Action em vez de criar seus próprios delegados. Por exemplo, o código abaixo que define um tipo EmployeeParameterDelegate que usa um objeto Employee como parâmetro e retorna nulo. 

```csharp
private delegate void EmployeeParameterDelegate(Employee employee);
private static EmployeeParameterDelegate EmployeeParameterMethod;
```


A primeira instrução deste código define o delegado EmployeeParameterDelegate. A declaração seguinte declara uma variável desse tipo. Estas intruções poderiam ser resumidas em uma linha declara uma variável comparável do tipo ```Action<Employee>```.

```csharp
private static Action<Employee> EmployeeParameterMethod2;

// A method that takes a Person as a parameter.
private static void PersonParameter(Person person) { }

// Use contravariance to set EmployeeParameterMethod = PersonParameter. 
EmployeeParameterMethod = PersonParameter;
EmployeeParameterMethod2 = PersonParameter;
```

Um Action delegate é igual ao delegate Func, exceto que o Action delegate não retorna um valor. Em outras palavras, um Action delegate pode ser usado com um método que possui um tipo de retorno nulo.
- No Action o tipo de retorno deve ser nulo.
- O Action pode ter de 0 a 16 parâmetros de entrada.
- O Action pode ser usado com métodos anônimos ou expressões lambda.


```csharp
public static void AddNumbers(string funcao, int a, int b)
{
    var soma = a + b;
    Console.WriteLine(funcao + " AddNumbers: " + soma);
}

static void Main(string[] args)
{
    Action<string, int, int> soma_action = AddNumbers;
    soma_action("Action", 100, 5);
}
```


Você pode inicializar um delegado Action usando a palavra-chave new ou atribuindo diretamente um método:


```csharp
Action<string, int, int> soma_action = AddNumbers;
Action<string, int, int> soma_action2 = new Action<string, int, int>(AddNumbers);
```


Um método anônimo também um expressão Lambda pode ser atribuído a um Action delegate, por exemplo:


```csharp
Action<int> AnonimaActionDel = delegate (int i)
{
    Console.WriteLine("Action Anonima Numero: " + i);
};
AnonimaActionDel(10);

Action<int> LambdaActionDel = i => Console.WriteLine("Action Lambda Numero: " + i);
LambdaActionDel(10);
```


Exemplos de declaração de um delegado Action:


```csharp
public Action OnChange { get; set; }
public Action<string> OnChangeParam;
public event Action OnChange = delegate { };
public Action<string> OnChangeParam = delegate (string str) { };
```


### Predicate

Um predicado também é um delegate, como os delegates Func e Action. Representa um método que contém um conjunto de critérios e verifica se o parâmetro passado atende a esses critérios ou não(retornar um booleano - verdadeiro ou falso).
- No Predicate o tipo de retorno deve ser um booleano.
- O Predicate pode ter de 0 a 16 parâmetros de entrada.
- O Predicate pode ser usado com métodos anônimos ou expressões lambda.

```csharp
public static bool IsUpperCase(string str)
{
    return str.Equals(str.ToUpper());
}

Predicate<string> Predicate_isUpper = IsUpperCase;

bool result = Predicate_isUpper("hello world!!");
Console.WriteLine("Predicate: " + result); // Predicate: False

result = Predicate_isUpper("HELLO!");
Console.WriteLine("Predicate: " + result); // Predicate: True

```

Um método anônimo e expressão lambda também pode ser atribuído a um tipo de delegate do Predicate, como mostrado abaixo.


```csharp
Predicate<string> AnonimaPredicate = delegate (string s) { return s.Equals(s.ToUpper()); };
// Anonima Predicate: False
Console.WriteLine("Anonima Predicate: " + AnonimaPredicate("olá mundo !!"));

Predicate<string> LambdaPredicate = s => s.Equals(s.ToUpper());
// Lambda Predicate: False
Console.WriteLine("Lambda Predicate: " + LambdaPredicate("olá mundo !!"));
```

### Converter

Representa um método que converte um objeto de um tipo para outro tipo.

```csharp
public delegate TOutput del_converter<in TInput, out TOutput>(TInput input);
```

- **TInput**: O tipo de objeto que deve ser convertido. Este parâmetro de tipo é contravariante. Ou seja, você pode usar o tipo que você especificou ou qualquer tipo que seja menos derivado. 
- **TOutput**: O tipo para o qual o objeto de entrada deve ser convertido. Este parâmetro de tipo é covariante. Ou seja, você pode usar o tipo especificado ou qualquer tipo mais derivado. 
- **TInput input**: método que realiza a conversão.

```csharp
public static string ConvertUsuario_ToString(Usuario user)
{
    return user.Nome;
}

del_converter<Usuario, string> del_03 = ConvertUsuario_ToString;

var romeu = new Usuario("Romeu", 10);
var nome = del_03(romeu);
Console.WriteLine(nome);
```


A seguir dois exemplos de código. O primeiro demonstra o delegado ```Converter<TInput, TOutput>``` com o método ConvertAll da classe Array e o segundo demonstra o delegado com o método ConvertAll da classe genérica List <T> .

```csharp
public class Usuario
{
    public string Nome { get; set; }
    public int Idade { get; set; }

    public Usuario(string nome, int idade)
    {
        this.Nome = nome;
        this.Idade = idade;
    }
}

class Program
{
    public delegate TOutput del_converter<in TInput, out TOutput>(TInput input);

    static void Main(string[] args)
    {
        del_converter<Usuario, string> del_03 = ConvertUsuario_ToString;

        var romeu = new Usuario("Romeu", 10);
        var nome = del_03(romeu);
        Console.WriteLine(nome);

        Console.WriteLine("=========FloatOriginal============");

        // Crie uma matriz de objetos PointF.
        PointF[] apf = { new PointF (27.8F, 32.62F),
            new PointF (99.3F, 147.273F), new PointF (7.5F, 1412.2F)};

        // Exibe cada elemento na matriz PointF.
        foreach (PointF p in apf) Console.WriteLine(p);

        // Converte cada elemento PointF em um objeto Point.
        // Repare que é utilizado a classe Array com o ConvertAll
        Point[] ap = Array.ConvertAll(apf,
                new Converter<PointF, Point>(Array_PointFToPoint));

        // Exibe cada elemento na matriz Point.
        Console.WriteLine();
        Console.WriteLine("======Converter Float Array to int======");
        foreach (Point p in ap) Console.WriteLine(p);

        Console.WriteLine();
        Console.WriteLine("======Converter Usuarios List to string======");

        List<Usuario> users = new List<Usuario>()
        {
            new Usuario("Romeu", 10),
            new Usuario("Julieta", 90),
            new Usuario("Hamlet", 55)
        };

        // Repare que é utilizado o objeto users com o ConvertAll
        List<string> nomes = users.ConvertAll<string>(new Converter<Usuario, string>(ConvertUsuario_ToString));

        foreach (var p in nomes) Console.WriteLine(p);

        Console.ReadKey();
    }

    public static Point Array_PointFToPoint(PointF pf)
    {
        return new Point(((int)pf.X), ((int)pf.Y));
    }

    public static string ConvertUsuario_ToString(Usuario user)
    {
        return user.Nome;
    }
}
```

### Comparison<T> Delegate 

Esse tipo permite a classificação personalizada.É frequentemente usado com Array.Sort ou List.Sort. Implementamos Comparison (T) usando seu construtor. Ele é um método que recebe 2 parâmetros e retorna um int. 

```csharp
public delegate int del_comparison<in T>(T x, T y);
```


- **T**: O tipo dos objetos a serem comparados.Este parâmetro de tipo é contravariante. Ou seja, você pode usar o tipo que você especificou ou qualquer tipo que seja menos derivado.
- **X**: O primeiro objeto a comparar.
- **Y**: O segundo objeto para comparar.

```csharp
private static int CompareUsuarios(Usuario e1, Usuario e2)
{
    var comparar = e1.Nome.Length.CompareTo(e2.Nome.Length);
    Console.WriteLine(e1.Nome + " CompareTo " + e2.Nome + ":" + comparar);
    return comparar;
}

del_comparison<Usuario> del_03 = CompareUsuarios;

var romeu = new Usuario("Romeu", 10);
var julieta = new Usuario("Julieta", 90);
var nome = del_03(romeu, julieta);
Console.WriteLine(nome);
```

Valor de retorno é um número inteiro(Int32) que indica os valores relativos de x e y , conforme mostrado na tabela a seguir.
|     Valor          |     Significado            |
|--------------------|----------------------------|
|     Menos que 0    |     x   é menor que y .    |
|     0 0            |     x   é igual a y .      |
|     Maior que 0    |     x   é maior que y .    |

```csharp
public class Usuario
{
    public string Nome { get; set; }
    public int Idade { get; set; }

    public Usuario(string nome, int idade)
    {
        this.Nome = nome;
        this.Idade = idade;
    }
}

class Program
{
    public delegate int del_comparison<in T>(T x, T y);

    static void Main(string[] args)
    {
        del_comparison<Usuario> del_03 = CompareUsuarios;

        var romeu = new Usuario("Romeu", 10);
        var julieta = new Usuario("Julieta", 90);
        var nome = del_03(romeu, julieta);
        Console.WriteLine(nome);

        Console.WriteLine("======Comparison Nome Usuarios List======");

        Comparison<Usuario> UsuariosComparer = new Comparison<Usuario>(CompareUsuarios);

        List<Usuario> users = new List<Usuario>()
        {
            new Usuario("Romeu", 10),
            new Usuario("Julieta", 90),
            new Usuario("Hamlet", 55)
        };

        users.Sort(UsuariosComparer);

        foreach (var p in users)
            Console.WriteLine("Nome = " + p.Nome + " e Idade = " + p.Idade);

        Console.WriteLine();
        Console.WriteLine("======Comparison Anonima Idade Usuarios List======");

        Comparison<Usuario> AnomIdadeComparer = new Comparison<Usuario>((Usuario u1, Usuario u2) =>
        {
            return u2.Idade.CompareTo(u1.Idade);
        });

        users.Sort(AnomIdadeComparer);

        foreach (var p in users)
            Console.WriteLine("Nome = " + p.Nome + " e Idade = " + p.Idade);

        Console.WriteLine();
        Console.WriteLine("======Comparison Lambda Lenght Usuarios Array======");

        // Repare que é utilizado o objeto users com o ConvertAll
        List<string> nomes = users.ConvertAll<string>(new Converter<Usuario, string>(ConvertUsuario_ToString));

        var array_num = nomes.ToArray();

        // Use lambda to sort on length.
        Array.Sort(array_num, (a, b) => a.Length.CompareTo(b.Length));

        Console.WriteLine("RESULT: {0}", string.Join(";", array_num));
        Console.ReadKey();
    }

    public static string ConvertUsuario_ToString(Usuario user)
    {
        return user.Nome;
    }

    private static int CompareUsuarios(Usuario e1, Usuario e2)
    {
        var comparar = e1.Nome.Length.CompareTo(e2.Nome.Length);
        Console.WriteLine(e1.Nome + " CompareTo " + e2.Nome + ":" + comparar);
        return comparar;
    }
}
```

### Problemas com Delegate

Os delegates têm alguns problemas que podem ser resolvidos com os eventos. Esses problemas são:
1.	Qualquer um pode usar um operador de atribuição que pode sobrescrever as referências de métodos.

```csharp
static void Main(string[] args)
{
    //1.	Qualquer um pode usar um operador de atribuição 
    //      que pode sobrescrever as referências de métodos.
    Console.WriteLine();
    Console.WriteLine("======Problema delegate: Sobrescreve metodo associados======");
    Action act = Display;
    act += Show;
    act += Display;
    act();

    Action act_erro = Display;
    act_erro += Show;

    Console.WriteLine("Aqui não tem o +");
    act_erro = Display;
    act_erro();

    Console.ReadKey();
}

static void Display()
{
    Console.WriteLine("Display");
}

static void Show()
{
    Console.WriteLine("Show");
}

```
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/delegadoproblem.png" alt="Image" width="500px" />
</p>


2.	O delegado pode ser chamado em qualquer lugar do código, o que pode violar a regra do encapsulamento.

```csharp
private class Room
{
    public Action<int> OnHeatAlert;
    int temp;
    public int Temperature
    {
        get { return this.temp; }
        set
        {
            temp = value;
            if (temp > 60)
            {
                if (OnHeatAlert != null)
                    OnHeatAlert(temp);
            }
        }
    }
}

static void Main(string[] args)
{
    //2.  O delegado pode ser chamado em qualquer lugar do código, 
    //      o que pode violar a regra do encapsulamento.
    Console.WriteLine();
    Console.WriteLine("======Problema delegate: Pode ser chamado em qualquer lugar do código======");

    Room room = new Room();
    room.OnHeatAlert = Alarm;
    // OnHeatAlert será chamado
    room.Temperature = 90;
    room.Temperature = 15;
    // OnHeatAlert será chamado novamente o que não deveria ocorrer
    // porque o quarto não está quente (temp> 60) no set do valor Temperature
    // Temperature é propriedade de Room. Delegado é chamado fora da classe Room
    room.OnHeatAlert(room.Temperature);

    Console.ReadKey();
}

static void Alarm(int temp)
{
    Console.WriteLine("Turn On AC, Its hot. Room temp is {0}", temp);
}
```

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/delegadoencapsula.png" alt="Image" width="100%" />
</p>



**Sumário**
- Delegates são ponteiros de função. Eles armazenam a referência de método (s) dentro de um delegate.
- Delegate pode ser chamado em qualquer lugar do código para chamar o (s) método (s).
- A covariância no delegate é aplicada no tipo de retorno de um método.
- A contravariância no delegate é aplicada no parâmetro de entrada de um método.
- O Action delegate armazena a referência de um método que não retorna um valor.
- O Func delegate armazena a referência de um método que retorna um valor.
- O Predicate delegate armazena a referência de um método que usa um parâmetro de entrada e retorna um valor bool.
- A expressão Lambda é usada para criar um método anônimo.

### EVENTS

Eventos permitem que uma classe ou objeto notifique outras classes ou objetos quando ocorrer algo de interesse.Evento é uma ação que é executada quando uma condição especificada é satisfeita. Notifica todos os seus assinantes sobre a ação que será executada. Por exemplo, quando um evento do Windows 10 foi lançado, a Microsoft notificou todos os clientes para atualizar seu SO gratuitamente. Portanto, neste caso, a Microsoft é uma publicadora que lançou (levantou) um evento do Windows 10 e notificou os clientes sobre o assunto, e os clientes são os assinantes do evento e participaram do evento.

Da mesma forma, o evento C# é usado na classe para fornecer notificações aos clientes dessa classe quando algo acontece com seu objeto. Eventos são declarados usando delegates. Portanto, uma classe que contém a definição de um evento e seu representante é chamada Publisher. Por outro lado, uma classe que aceita o evento e fornece um manipulador de eventos é chamada Subscriber.
- A classe que envia (ou chamam) o evento é chamado de Publisher
- As classes que recebem (ou manipulam) os eventos são chamadas de Subscribers

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/publisher.png" alt="Image" width="500px" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/subscribers.png" alt="Image" width="500px" />
</p>


Um padrão Publisher-Subscriber no desenvolvimento de aplicativos é bastante popular, pois é uma solução reutilizável para um problema recorrente. Você pode ser Subscriber de um evento e ser notificado quando o Publisher gerar um novo evento. Isso é usado para estabelecer um acoplamento loose entre os componentes de um aplicativo. Os eventos têm as seguintes características ...
- O publisher determina quando um evento é gerado
- Os subscribers determinam que ação é tomada em resposta ao evento
- Um evento pode ter vários subscribers 
- Um subscriber pode manipular vários eventos de vários publishers
- Os eventos geralmente são usados para sinalizar ações do usuário
- Os eventos são baseados no delegado EventHandler e na classe base EventArgs
- Evento sempre é um membro de dados de uma classe ou um struct. Não pode ser declarado dentro de um método.

Delegados formam a base para o sistema de eventos em C#. O exemplo abaixo mostra uma abordagem incorreta  de uma classe expondo e delegate público invés de evento.

```csharp
public class Publisher
{
    public Action<string> OnChangeParam;

    public void Raise(string str)
    {
        if (OnChangeParam != null)
        {
            OnChangeParam(str);
        }
    }
}

public class Subscriber
{
    //Metodo ao ser adicionado ao evento/delegate
    public void OnMethodName(string a)
    {
        Console.WriteLine("Event raised to method " + a);
    }
}

public static void CreateAndRaise()
{
    Publisher publisher = new Publisher();
    Subscriber subscriber = new Subscriber();

    publisher.OnChangeParam += subscriber.OnMethodName;
    publisher.OnChangeParam += subscriber.OnMethodName;
    // Sobrescreveu os outros métodos atribuídos
    publisher.OnChangeParam = (str) => Console.WriteLine("Event raised to method 3" + str);

    // Atribuiu null e chamou diretamente o metodo/delegate
    publisher.OnChangeParam = null;
    publisher.OnChangeParam(null);

    publisher.Raise("CreateAndRaise");
}
```

Ao chamar CreateAndRaise, seu código cria uma nova instância do Publisher, assina o evento com dois métodos diferentes e, em seguida, gera o evento chamando publisher.Raise. A classe Publisher não tem conhecimento de nenhum assinante. Isso apenas levanta o evento. Se não houvesse assinantes para um evento, a propriedade OnChangeParam seria nula. É por isso que o método Raise verifica se o OnChangeParam não é nulo.

Embora esse sistema funcione, existem algumas fraquezas, pois nada impede que usuários externos da classe chamem diretamente publisher.OnChangeParam(null) para qualquer os assinantes. Além disso, permite também a inscrição do método usando = em vez de += ou -=, ocorrendo substituição dos outros métodos atribuídos anteriormente.

Vantagens dos Eventos em relação aos delegates:
1.	Event encapsula um delegate; evita a substituição de uma referência de método restringindo o uso de atribuição do operador =.
    - O evento sempre é inscrito usando += (Ex.: object.EventName + = OnMethodName);
    - O evento é cancelado com o uso de -= (Ex.: object.EventName -= OnMethodName);
    - Não pode object.EventName = OnMethodName

2.	Ao contrário do delegate, o evento não pode ser chamado fora da classe, o que garante que o evento será chamado apenas quando uma determinada codificação estiver em conformidade.

É uma boa convenção de nomenclatura postfixar um nome de delegado personalizado com “EventHandler” somente quando for usado com o evento. Assim como prefixar o nome de métodos com On somente quando for usado com eventos, por exemplo, OnAlert. A exemplo abaixo mostra um exemplo modificado da classe Publisher que usa a sintaxe do evento.

```csharp
public class Publisher_Event
{
    public event Action<string> ActionParEventHandler;
    public event Func<string, bool> FuncEventHandler = delegate (string str) { return str == "2"; };

    public void Raise(string str)
    {
        ActionParEventHandler(str);
        var result = FuncEventHandler(str);
        Console.WriteLine("result:" + result);
    }
}

public class Subscriber
{
    //Metodo ao ser adicionado ao evento/delegate
    public void OnMethodName(string a)
    {
        Console.WriteLine("Event raised to method " + a);
    }
}

public static void CreateAndRaise_Event()
{
    // Instancia um objeto publicador de evento e de assinante de evento
    Publisher_Event publisher = new Publisher_Event();
    Subscriber subscriber = new Subscriber();

    publisher.ActionParEventHandler += subscriber.OnMethodName;
    publisher.ActionParEventHandler += subscriber.OnMethodName;

    //Não deixa sobrescrever os métodos
    //publisher.ActionParEventHandler = subscriber.OnMethodName;

    //Não deixa chamar diretamente o delegate E
    //publisher.ActionParEventHandler("4");

    publisher.Raise("CreateAndRaise_Event");
}
```
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/createandraise.png" alt="Image" width="400px" />
</p>

 

Usando a sintaxe do evento, há algumas mudanças interessantes. Primeiro, você não está mais usando uma propriedade pública, mas um campo público. Normalmente, isso seria um passo para trás. No entanto, com a sintaxe do evento, o compilador protege seu campo de acesso indesejado.

Um evento não pode ser atribuído diretamente ao operador (com o = em vez de + =). Portanto, você não corre o risco de alguém remover todas as assinaturas anteriores, como na sintaxe do delegado.
Outra mudança é que nenhum usuário externo pode promover seu evento. Ele pode ser gerado apenas pelo código que faz parte da classe que definiu o evento.

O C# fornece alguns delegates internos importantes para implementar eventos:
- **EventHandler**
- **PropertyChangedEventHandler**

Se não tivessevemos atribuído um valor ao declarar o delegado, assim:

```csharp
public event Action<string> ActionParEventHandler;
```

Teríamos problema ao chamar o método de não tivéssemos atribuído nenhum assinante ao publicador:

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/nenhumassinante.png" alt="Image" width="100%" />
</p>
 

Utilizando a sintaxe especial EventHandler ou EventHandler<T> para inicializar o evento em um delegate não atribuído valor, você pode remover a verificação nula em torno do aumento do evento, pois pode ter certeza de que o evento nunca é nulo. Usuários externos da sua classe não podem definir o evento como nulo; somente membros da sua classe podem. Desde que nenhum dos outros membros da classe defina o evento como nulo, você pode assumir com segurança que ele sempre terá um valor.

### EventHandler

Como o manipulador de eventos agora usa dois parâmetros, é necessário revisar a declaração do evento, para que o delegado que ele usa reflete esses parâmetros. Você pode criar um novo delegado, mas o .NET Framework define um delegado genérico do EventHandler que facilita isso. Basta usar o tipo EventHandler e incluir o tipo de dados do segundo parâmetro, OverdrawnEventArgs neste exemplo, como o parâmetro de tipo do delegado genérico.

A Microsoft recomenda que todos os eventos forneçam dois parâmetros. O .NET Framework possui uma maneira padrão de manipular eventos que usa dois parâmetros: o EventHandler. O EventHandler é um evento definido no namespace System que é pré-conectado a um delegado que define um método do tipo de retorno nulo.

public delegate void EventHandler(object sender, EventArgs e);

Por padrão, é necessário um objeto sender e alguns argumentos de evento.
- **sender**: primeiro parâmetro é de um tipo System.Object que se refere à instância (onde o evento foi definido) que gera o evento, ou nulo, se for proveniente de um método estático.
- **EventArgs**: contém dados do evento. Se o evento não tiver dados para passar, o segundo parâmetro é simplesmente o valor do campo EventArgs.Empty. No entanto, se ele tiver um valor para passar, será encapsulado em um tipo derivado de EventArgs. Usando EventHandler <T>, você pode especificar o tipo de argumento do evento que deseja usar.

```csharp
public class MyArgs : EventArgs
{
    public MyArgs(int value)
    {
        Value = value;
    }
    public int Value { get; set; }
}

public class Publisher
{
    public event EventHandler<MyArgs> OnChange = delegate { };
    public void Raise()
    {
        OnChange(this, new MyArgs(42));
    }
}

class Program
{
    static void Main(string[] args)
    {
        CreateAndRaise();
        Console.ReadKey();
    }

    public static void CreateAndRaise()
    {
        Publisher p = new Publisher();
        p.OnChange += (sender, e) => Console.WriteLine("Event raised: {0}", e.Value);
        p.Raise();
    }
}
```


A classe Publisher usa um ```EventHandler<MyArgs>```, que especifica o tipo dos argumentos do evento. Ao gerar esse evento, você deve passar uma instância do MyArgs. Os assinantes do evento podem acessar os argumentos e usá-los. Embora a implementação do evento use um campo público, você ainda pode personalizar a adição e remoção de assinantes. Isso é chamado de “custom event accessor”. O exemplo abaixo mostra um exemplo de criação de um acessador de evento personalizado para um evento.


```csharp
public class Publisher_Lock
{
    private event EventHandler<MyArgs> _onChange = delegate { };
    public event EventHandler<MyArgs> ChangeEventHandler
    {
        add
        {
            lock (_onChange)
            {
                _onChange += value;
            }
        }
        remove
        {
            lock (_onChange)
            {
                _onChange -= value;
            }
        }
    }
    public void Raise()
    {
        _onChange(this, new MyArgs(42));
    }
}
```


Um acessador de evento personalizado se parece muito com uma propriedade com um acessador get e set. Em vez de obter e definir, você usa adicionar e remover. É importante bloquear e adicionar e remover assinantes para garantir que a operação seja segura para threads.

Se você usar a sintaxe regular de eventos, o compilador gerará o acessador para você. Isso deixa claro que os eventos não são delegados; eles são um invólucro conveniente para os delegados. Os delegados são executados em uma ordem seqüencial. Geralmente, os delegados são executados na ordem em que foram adicionados, embora isso não seja especificado na CLI (Common Language Infrastructure), portanto, você não deve depender disso.

Uma coisa que é resultado direto da ordem seqüencial é como lidar com exceções. O exemplo abaixo mostra um exemplo em que um dos assinantes de eventos gera um erro.


```csharp
public static void CreateAndRaiseError()
{
    Publisher p = new Publisher();
    p.ChangeEventHandler += (sender, e) => Console.WriteLine("Subscriber 1 called");
    p.ChangeEventHandler += (sender, e) => { throw new Exception(); };
    p.ChangeEventHandler += (sender, e) => Console.WriteLine("Subscriber 3 called");
    p.Raise();
}
```

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/raiseerror.png" alt="Image" width="100%" />
</p>

Como você pode ver, o primeiro assinante é executado com êxito, o segundo gera uma exceção e o terceiro nunca é chamado. Se esse não é o comportamento que você deseja, é necessário aumentar manualmente os eventos e lidar com as exceções que ocorrerem. Você pode fazer isso usando o método GetInvocationList declarado na classe base System.Delegate. O exemplo abaixo mostra um exemplo de recuperação de assinantes e enumeração manual deles.


```csharp
public class Publisher
{
    public event EventHandler<MyArgs> ChangeEventHandler = delegate { };
    public void Raise()
    {
        var exceptions = new List<Exception>();

        foreach (Delegate handler in ChangeEventHandler.GetInvocationList())
        {
            try
            {
                handler.DynamicInvoke(this, new MyArgs(42));
            }
            catch (Exception ex)
            {
                exceptions.Add(ex);
            }
        }

        if (exceptions.Any())
            throw new AggregateException(exceptions);
    }
}

public static void CreateAndRaiseError()
{
    Publisher p = new Publisher();
    p.ChangeEventHandler += (sender, e) => Console.WriteLine("Subscriber 1 called");
    p.ChangeEventHandler += (sender, e) => { throw new Exception(); };
    p.ChangeEventHandler += (sender, e) => Console.WriteLine("Subscriber 3 called");

    try
    {
        p.Raise();
    }
    catch (AggregateException ex)
    {
        Console.WriteLine(ex.InnerExceptions.Count);
    }
}
```
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/subscribercalled.png" alt="Image" width="300px" />
</p>


### PropertyChangedEventHandler

PropertyChangedEventHandler é um delegate definido no namespace System.ComponentModel. É usado com evento para referir um método que será chamado sempre que uma Propriedade for alterada em um componente.

```csharp
public delegate void PropertyChangedEventHandler(object sender, PropertyChangedEventArgs e)
```

O evento PropertyChanged usa um delegado PropertyChangedEventHandler na interface INotifyPropertyChanged. A classe, que implementa a interface INotifyPropertyChanged, deve definir a definição de evento PropertyChanged.

```csharp
public class Person : INotifyPropertyChanged
{
    private string name;
    public event PropertyChangedEventHandler PropertyChanged;

    public Person()
    {
    }
    public string PersonName
    {
        get { return name; }
        set
        {
            name = value;
            // Call OnPropertyChanged whenever the property is updated
            OnPropertyChanged("PersonName");
        }
    }
    // Create the OnPropertyChanged method to raise the event
    protected void OnPropertyChanged(string name)
    {
        PropertyChangedEventHandler handler = PropertyChanged;
        if (handler != null)
        {
            handler(this, new PropertyChangedEventArgs(name));
        }
    }
}

class Program
{
    static void Main(string[] args)
    {
        Person person = new Person();
        person.PropertyChanged += OnPropertyChanged;
        person.PersonName = "Ali";
        Console.ReadKey();
    }

    private static void OnPropertyChanged(object sender, PropertyChangedEventArgs e)
    {
        Person person = (Person)sender;
        Console.WriteLine("Property [{0}] has a new value = [{1}]",
        e.PropertyName, person.PersonName);
    }
}
```

## Implementar manipulação de exceções 
- **Manipular tipos de exceções, incluindo exceções SQL(SQLException), exceções de rede (NetworkException/TransactionException) , exceções de comunicação(CommunicationException) , exceções de tempo limite de rede (TimeoutException); usar declarações de captura; usar uma classe base de uma exceção; implementar blocos try-catch-finally; lançar exceções; relançar uma exceção; criar exceções personalizadas; manipular exceções internas (InnerException); manipular exceções agregadas (AggregateException)**

### MANIPULAÇÃO DE EXCEÇÃO

Não importa quão bem você projete um aplicativo, os problemas ainda são inevitáveis. Os usuários inserem valores inválidos, os arquivos indispensáveis serão excluídos, talvez você queira gravar um arquivo no disco e o disco esteja cheio, conexões críticas de rede falharão, você tenta se conectar a um banco de dados, mas o servidor de banco de dados não está disponível ou existe outra condição inesperada. Para evitar e se recuperar desses tipos de problemas, um programa deve executar:
- **Verificação de erros**
- **Tratamento de exceções.**

### VERIFICAÇÃO DE ERROS (veja mais detalhes no arquivo 4-Depurar >> Validando entradas)

A verificação de erros é o processo de antecipar erros, verificar se eles ocorrerão e contorná-los. Por exemplo, se o usuário precisar inserir um número inteiro em uma caixa de texto, eventualmente alguém inserirá um valor não numérico. Se o programa tentar analisar o valor como se fosse um número inteiro, ele falhará. Em vez de travar, o programa deve validar o texto para ver se faz sentido antes de tentar analisá-lo. O método int.TryParse faz as duas coisas, tentando analisar um valor de texto e retornando um indicador de erro se ele falhar. 

Se você puder, geralmente é melhor procurar proativamente problemas antes que eles ocorram, em vez de reagir a eles depois que eles acontecem. Você pode reduzir a necessidade desse tipo de verificação de erro removendo oportunidades para o usuário inserir valores inválidos. Por exemplo, se o programa usar um controle NumericUpDown ou TrackBar em vez de um TextBox, o usuário não poderá inserir um número inteiro inválido, como "dez" ou "1,2".

Da mesma forma, antes de abrir um arquivo ou fazer o download de um arquivo em uma rede, o programa pode verificar se o arquivo existe e se a conexão de rede está presente. Se o programa detectar esse tipo de erro, poderá informar ao usuário e cancelar qualquer operação que esteja tentando, em vez de apenas tentar abri-lo e manipular um erro se o arquivo não estiver lá.

### TRATAMENTO DE EXCEÇÕES

Ao contrário da verificação de erros, o tratamento de exceções é o processo de proteger o aplicativo quando ocorre um erro inesperado. Mesmo que você valide a entrada do usuário, procure os arquivos e conexões de rede necessários e verifique todos os outros erros que puder imaginar, o programa ainda poderá encontrar situações inesperadas. Um arquivo pode ficar corrompido; uma conexão de rede que estava presente pode falhar; o sistema pode ficar sem memória; ou uma biblioteca de códigos que você está usando e sobre a qual você não tem controle pode lançar uma exceção.

Em vez de trabalhar com códigos de erro, o .NET Framework usa exceções para sinalizar erros. Nesses casos, um programa pode se proteger usando blocos try-catch-finally. Você também pode usar essas exceções para sinalizar erros que ocorrem em seus próprios aplicativos e até criar tipos de exceção personalizados para sinalizar erros específicos.

É importante saber como trabalhar com exceções para que você possa implementar uma estratégia bem projetada para lidar ou gerar erros. A geração de informações de exceção também adiciona uma sobrecarga extra ao programa; portanto, você geralmente obtém melhor desempenho se antecipar erros antes que eles aconteçam.

### Manipulando exceções

Quando ocorre um erro em algum lugar de um aplicativo, uma exceção é gerada. As exceções têm algumas vantagens em comparação com os códigos de erro. Uma exceção é um objeto em si que contém dados sobre o erro que ocorreu. Ele não apenas possui uma mensagem amigável, mas também contém o local em que o erro ocorreu e pode até armazenar dados extras, como um endereço em uma página que oferece alguma ajuda. Se uma exceção não for tratada, fará com que o processo atual seja encerrado. Como o exemplo abaixo onde o aplicativo gera um erro e é encerrado.
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/formatexception.png" alt="Image" width="100%" />
</p>



O método int.Parse lança uma exceção do tipo FormatException quando a sequência não é um número válido. Lançar uma exceção interrompe a execução do seu aplicativo. Em vez de continuar na linha a seguir, o tempo de execução percorre através da pilha de chamadas, procurando pelo código que captura e manipula a exceção. Se esse local não puder ser encontrado, a exceção não será tratada e encerrará o aplicativo. 

Você não deve lançar exceções ao lidar com as situações esperadas. Você sabe que quando os usuários começam a inserir informações em seu aplicativo, eles cometem erros. Talvez eles digitam um número no formato errado ou se esqueçam de inserir um campo obrigatório. Não é recomendável criar uma exceção para esses tipos de situações esperadas.O tratamento de exceções altera o fluxo normal esperado do seu programa. Isso torna mais difícil ler e manter o código que usa exceções, especialmente quando elas são usadas em situações normais.

O uso de exceções também gera um leve impacto no desempenho. Como o tempo de execução precisa pesquisar todos os blocos externos de captura até encontrar um bloco correspondente e, quando não for, deve procurar se um depurador está conectado, leva um pouco mais de tempo para manipular. Quando ocorrer uma situação real inesperada que encerre o aplicativo, isso não será um problema. Mas para o fluxo regular do programa, isso deve ser evitado. Em vez disso, você deve ter a validação adequada e não confiar apenas em exceções.

Quando você precisa lançar uma exceção, é importante saber quais exceções já estão definidas no .NET Framework. Como os desenvolvedores estão familiarizados com essas exceções, eles devem ser usados sempre que possível. Algumas exceções são lançadas apenas pelo tempo de execução. Você não deve usar essas exceções em seu próprio código. A tabela abaixo lista essas exceções.

|     Nome           |     Descrição               |
|--------------------|-----------------------------|
|     ArithmeticException      |     Uma classe base para   outras exceções que ocorrem durante operações aritméticas.    |
|     ArrayTypeMismatchException     |     Lançado quando você   deseja armazenar um elemento incompatível dentro de uma matriz.    |
|     DivideByZeroException     |    Lançado quando você   tenta dividir um valor por zero.     |
|     IndexOutOfRangeException       |     Lançado quando você   tenta acessar uma matriz com um índice menor que zero ou maior que o tamanho   da matriz.    |
|     InvalidCastException   |     Lançado quando você   tenta converter um elemento em um tipo incompatível.    |
|     NullReferenceException         |     Lançado quando você   tenta fazer referência a um elemento que é nulo.     |
|     OutOfMemoryException     |     Lançado ao criar um   novo objeto falha porque o CLR não possui memória suficiente disponível.    |
|     OverflowException     |     Lançada quando uma   operação aritmética transborda em um contexto verificado.     |
|     StackOverflowException   |     Lançado quando a   pilha de execução está cheia. Isso pode acontecer em uma operação recursiva   que não sai.      |
|     TypeInitializationException   |    Lançado quando um   construtor estático lança uma exceção que não é tratada.    |

Para lidar com uma exceção, você pode usar uma instrução try/catch/finally. 

### Blocos try-catch-finally

O bloco try-catch- finally permite que um programa capture erros inesperados e lide com eles. Na verdade, esse bloco consiste em três seções: uma seção try, uma ou mais seções de catch e uma seção finally. 
- Deve ser usado em torno de declarações que possam causar exceção
- Exceções são representadas por classes derivadas de Exception
- Esta classe identifica o tipo de exceção e contém propriedades que possuem detalhes sobre a exceção

A seção try é necessária e você deve incluir o código que pode gerar uma exceção com uma instrução try. A quantidade de código que você coloca dentro de cada bloco try depende da situação. Você pode até aninhar outras seqüências try/catch/finally dentro de uma seção try para detectar erros sem sair da seção try original. Se você tiver várias instruções que podem lançar as mesmas exceções que precisam ser tratadas de maneira diferente, elas deverão estar em blocos try diferentes.

Você não precisa incluir catch ou finally e não precisa incluir nenhum código na seção catch ou finally. No C# 1, você também pode usar um bloco de captura sem um tipo de exceção. Isso pode ser usado para capturar exceções lançadas de outros idiomas, como C++, que não herdam de System.Exception (em C++, você pode lançar exceções de qualquer tipo). Atualmente, cada exceção que não herda de System.Exception é agrupada automaticamente em um System.Runtime.CompilerServices.RuntimeWrappedException. Como essa exceção herda de System.Exception, não é mais necessário o bloco catch vazio. É importante garantir que seu aplicativo esteja no estado correto quando o bloco catch terminar. Isso pode significar que você precisa reverter as alterações feitas pelo seu bloco try antes da exceção ser lançada.

```csharp
string s = null;
try
{
    int i = int.Parse(s);
}
catch
{
    Console.WriteLine("The quantity must be an integer.");
}
```


Este código tenta analisar o valor da variável, se o valor não for um número inteiro, a instrução int.Parse emitirá uma exceção e a seção catch exibirá uma mensagem. Nesse caso, apenas uma mensagem é apropriada, independentemente da exceção lançada. Após a instrução try, você pode adicionar vários blocos de catch diferentes.

Você deve evitar usar diretamente a classe base Exception ao capturar e lançar exceções. Em vez disso, você deve tentar usar a exceção mais específica disponível. A tabela abaixo mostra exceções populares no .NET Framework que você pode usar em seus próprios aplicativos.

|     Nome                           |     Descrição         |
|------------------------------------|-----------------------|
|    Exception    |     A classe base para   todas as exceções. Tente evitar lançar e capturar essa exceção porque é muito   genérica.     |
|     ArgumentException   |     Lance essa exceção   quando um argumento para o seu método for inválido.  |
|     ArgumentNullException          |     Uma forma   especializada de ArgumentException que você pode lançar quando um de seus   argumentos for nulo e isso não for permitido.  |
|     ArgumentOutOfRangeException    |     Uma forma   especializada de ArgumentException que você pode lançar quando um argumento   estiver fora do intervalo permitido de valores.    |
|  FormatException   |   Lance essa exceção   quando um argumento não tiver um formato válido.  |
|     InvalidOperationException  |   Lance essa exceção   quando um método for chamado inválido para o estado atual do objeto.    |
|     NotImplementedException        |     Essa exceção é   frequentemente usada no código gerado, em que um método ainda não foi implementado.  |
|     NotSupportedException   |     Lance essa exceção quando   um método for invocado que você não oferece suporte.       |
|     ObjectDisposedException   |     Lance quando um   usuário da sua classe tenta acessar métodos quando Dispose já foi chamado.  |

O exemplo abaixo mostra um exemplo de captura de FormatException.

```csharp
string s = "NaN";

try
{
    int i = int.Parse(s);
}
catch (FormatException)
{
    Console.WriteLine("{0} is not a valid number. Please try again", s);
}
```


Se você incluir o ExceptionType, a variável é uma variável da classe ExceptionType que fornece informações sobre a exceção. Todas as classes de exceção fornecem uma propriedade Message que fornece informações textuais sobre a exceção. Às vezes, você pode exibir essa mensagem para o usuário, mas geralmente a mensagem é técnica o suficiente para ser confusa para os usuários. A tabela abaixo lista as propriedades da classe base System.Exception.

|     Propriedade       |     Descrição            |
|-----------------------|--------------------------|
|     StackTrace        |     Uma sequência que descreve todos os métodos atualmente em execução. Isso fornece uma maneira de rastrear qual método gerou a exceção e como esse método foi alcançado.  |
|     InnerException    |     Quando uma nova exceção é lançada porque ocorreu outra exceção, as duas são vinculadas à propriedade InnerException.   |
|     Message    |     Uma mensagem (esperançosamente) amigável para humanos que descreve a exceção.   |
|     HelpLink          |     Um nome de recurso uniforme (URN) ou localizador de recurso uniforme (URL) que aponta para um arquivo de ajuda.                                    |
|     HResult           |     Um valor de 32 bits que descreve a gravidade de um erro, a área na qual a exceção ocorreu e um número exclusivo para a exceção Esse valor é usado apenas ao cruzar limites   gerenciados e nativos.  |
|     Source            |     O nome do aplicativo que causou o erro. Se a Origem não estiver definida explicitamente, o nome do   assembly será usado.               |
|     TargetSite        |     Contém o nome do método que causou a exceção. Se esses dados não estiverem disponíveis, a propriedade será nula.                                 |
|     Data              |     Um dicionário de pares de chave/valor que você pode usar para armazenar dados extras para sua exceção. Esses dados podem ser lidos por outros blocos de captura e podem ser usados para controlar o processamento da exceção.    |

Ao usar um bloco catch, você pode usar um tipo de exceção e um identificador nomeado. Dessa forma, você efetivamente cria uma variável que manterá a exceção para você, para poder inspecionar suas propriedades. O exemplo abaixo mostra como fazer isso.

```csharp
try
{
    string s = Console.ReadLine();
    int i = int.Parse(s);
    Console.WriteLine("Parsed: {0}", i);
}
catch (FormatException e)
{
    Console.WriteLine("Message: {0}",e.Message);
    Console.WriteLine("StackTrace: {0}", e.StackTrace);
    Console.WriteLine("HelpLink: {0}", e.HelpLink);
    Console.WriteLine("InnerException: {0}", e.InnerException);
    Console.WriteLine("TargetSite: {0}", e.TargetSite);
    Console.WriteLine("Source: {0}", e.Source);
}

```
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/exceptiontype.png" alt="Image" width="100%" />
</p>


Se você incluir o ExceptionType, mas omitir a variável, a seção catch será executada para combinar os tipos de exceção mais específicos adicionando blocos catch extras. Como todas as exceções no .NET Framework são herdadas de System.Exception, você pode capturar todas as exceções possíveis capturando pelo tipo System.Exception. Os blocos catch devem ser especificados de mais específicos para menos específicos, porque esta é a ordem na qual o tempo de execução os examinará. Quando uma exceção é lançada, o primeiro bloco catch correspondente será executado. Se nenhum bloco de captura correspondente puder ser encontrado, a exceção ocorrerá. 

O .NET Framework define centenas de classes de exceção para representar diferentes condições de erro. A figura abaixo mostra a hierarquia de algumas das classes de exceção mais comuns e úteis definidas no namespace System. 

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/hierarquiaclasses.png" alt="Image" width="100%" />
</p>
 

O código abaixo mostra um exemplo de captura de dois tipos de exceção diferentes.

```csharp
string s = null;

try
{
    int i = int.Parse(s);
}
catch (ArgumentNullException ae)
{
    Console.WriteLine("You need to enter a value" + ae.Message);
}
catch (FormatException fe)
{
    Console.WriteLine("{0} is not a valid number. {1}", s, fe.Message);
}
finally
{
    Console.WriteLine("Program complete.");
    Console.ReadLine();
}
```


Se a sequência s for nula, será lançada uma ArgumentNullException. Se a sequência não for um número, será lançada uma FormatException. Usando diferentes blocos de captura, quando encontra um ExceptionType correspondente, o programa executa as instruções dessa seção de captura, cada uma à sua maneira e ignora as seções de captura restantes. 

Outro recurso importante do tratamento de exceções é a capacidade de especificar que determinado código sempre deve ser executado no caso de uma exceção. Isso pode ser feito usando o bloco finally junto com uma instrução try ou try/catch. A seção finally executa suas instruções quando as seções try e catch são concluídas, independentemente de como o código sai dessas seções. A seção finally sempre é executada, mesmo que o programa saia das seções try e catch por qualquer um dos seguintes motivos:
- O código na seção try é executado com êxito e nenhuma seção catch é executada.
- O código na seção try lança uma exceção e uma seção catch lida com isso.
- O código na seção try lança uma exceção e essa exceção não é capturada por nenhum seção catch.
- O código na seção try usa uma instrução de retorno para sair do método.
- O código em uma seção catch usa uma instrução de retorno para sair do método.
- O código em uma seção de captura gera uma exceção.

### Instrução Using

A instrução using se comporta de fato como uma sequência de try-finally com finalidade especial que chama o método Dispose do objeto em sua seção finally. Por exemplo, considere o seguinte código:

```csharp
internal class Pen : IDisposable
{
    private Color color;
    private int valor;

    public Pen(Color cpr, int value)
    {
        this.color = cpr;
        this.valor = value;
    }

    public void Dispose()
    {
        throw new NotImplementedException();
    }
}

using (Pen pen = new Pen(Color.Red, 10))
{
    // Use a caneta para desenhar ...
}
```


Isso é aproximadamente equivalente à seguinte sequência de try-finally:

```csharp
Pen pen2 = new Pen(Color.Red, 10);
try
{
    pen2 = new Pen(Color.Red, 10);
    // Use a pen para desenhar ...
}
finally
{
    if (pen2 != null) pen2.Dispose();
}
```


Isso significa que o programa chama o método Dispose da pen, não importa como ele saia do bloco using . Por exemplo, se as instruções no bloco executarem uma declaração de retorno ou lançarem uma exceção, o método Dispose ainda será chamado.

Obviamente, ainda existem situações em que um bloco finally não será executado. Por exemplo, quando o bloco try entra em um loop infinito, ele nunca sai do bloco try e nunca entra no bloco final. E em situações como falta de energia, nenhum outro código será executado. Todo o sistema operacional será encerrado. Há uma outra situação que você pode usar para impedir que um bloco finally seja executado. Obviamente, isso não é algo que você deseja usar regularmente, mas você pode ter uma situação em que apenas desligar o aplicativo é mais seguro do que executar blocos finally.

Impedir a execução do bloco finally pode ser alcançado usando o Environment.FailFast. Este método possui duas sobrecargas diferentes, uma que aceita apenas uma string e outra que aceita uma exceção. Quando esse método é chamado, a mensagem (e opcionalmente a exceção) é gravada no log de eventos do aplicativo Windows e o aplicativo é encerrado. A código abaixo mostra como você pode usar esse método. 

```csharp
string s = Console.ReadLine();
try
{
    int i = int.Parse(s);
    if (i == 42) Environment.FailFast("Special number entered");
}
finally
{
    Console.WriteLine("Program complete finally.");
}
```

Se estiver em modo Debug emite o seguinte erro:

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/mododebug.png" alt="Image" width="100%" />
</p>


Mas quando você executa esse aplicativo sem um depurador conectado, uma mensagem é gravada no log de eventos. Para visualizar o log criado, abra o Visualizador de Eventos, indo em "Iniciar" no Windows >>“Administrative Tools”. Quando a janela estiver aberta, abra o aplicativo "Event Viewer".

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/eventviewer.png" alt="Image" width="100%" />
</p>



A linha Programa concluído não será executada se 42 for inserido. Em vez disso, o aplicativo é encerrado imediatamente.  É importante garantir que seu bloqueio finally não cause nenhuma exceção. Quando isso acontece, o controle sai imediatamente do bloco finally e passa para o próximo bloco externo, se houver. A exceção original foi perdida e você não pode mais acessá-la.

Você deve capturar apenas uma exceção quando puder resolver o problema ou quando desejar registrar o erro. Por esse motivo, é importante evitar bloqueios gerais nas camadas inferiores do seu aplicativo. Dessa forma, você pode perder acidentalmente uma exceção importante, mesmo sem saber que isso aconteceu. O registro também deve ser feito em algum lugar mais alto no seu aplicativo. Dessa forma, você pode evitar o registro de erros duplicados em várias camadas no seu aplicativo.

### Exceções SQL

Além dessas exceções básicas, o .NET Framework define várias outras classes de exceção que têm uso mais especializado. Por exemplo, exceções SQL podem ocorrer quando um programa trabalha com bancos de dados do SQL Server.  O SQL Server usa a classe única System.Data.SqlClient.SqlException para representar todos os erros e exceções. Você pode usar as propriedades do objeto SqlException para determinar o que deu errado e qual a gravidade. A tabela abaixo descreve algumas das propriedades da classe SqlException mais úteis.

|     Propriedade      |     Descrição        |
|----------------------|-------------------------|
|     Class            |     Um número entre 0 e   25, indicando o tipo de erro.               |
|     Class (0–10)     |     Mensagens   informativas em vez de erros. e indicam problemas causados por erros nas   informações inseridas por um usuário.         |
|     Class (11–16)    |     Problemas do usuário   que podem ser corrigidos pelo usuário.        |
|     Class (17–19)    |     Você pode continuar   trabalhando, embora talvez não seja possível executar uma determinada   instrução.     17: O SQL Server   ficou sem um recurso configurável, como bloqueios. O DBA pode     conserte isso.     18: Um problema de   software interno não fatal.     19: O SQL Server   excedeu um limite de recurso não configurável.    |
|     Class (20–25)    |     Os valores 20 a 25   são fatais e a conexão com o banco de dados é fechada.     20: Ocorreu um   problema em uma declaração emitida pelo processo atual.     21: O SQL Server   encontrou um problema que afeta todos os processos em um banco de dados.     22: Uma tabela ou   índice foi danificado.     23: O banco de dados   é suspeito.     24: Problema de   hardware.     25: Erro do sistema.    |
|     LineNumber       |     Retorna o número da   linha no lote de comandos T-SQL ou procedimento armazenado que causou o erro.              |
|     Message          |     Uma mensagem   (esperançosamente) amigável para humanos que descreve a exceção.   |
|     Number       |     Retorna o número do   erro.         |
|     Procedure        |     Retorna o nome do   procedimento armazenado ou da chamada de procedimento remoto que causou o erro.       |

Abaixo segue um exemplo de tratamento erro utilizando a classe SqlException:

```csharp
string queryString = "EXECUTE NonExistantStoredProcedure";
StringBuilder errorMessages = new StringBuilder();
string connectionString = ConfigurationManager.ConnectionStrings["PeopleConnection"].ConnectionString;

using (SqlConnection connection = new SqlConnection(connectionString))
{
    SqlCommand command = new SqlCommand(queryString, connection);
    try
    {
        command.Connection.Open();
        command.ExecuteNonQuery();
    }
    catch (SqlException ex)
    {
        for (int i = 0; i < ex.Errors.Count; i++)
        {
            errorMessages.Append("Index #" + i + "\n" +
                "Message: " + ex.Errors[i].Message + "\n" +
                "LineNumber: " + ex.Errors[i].LineNumber + "\n" +
                "Source: " + ex.Errors[i].Source + "\n" +
                "Procedure: " + ex.Errors[i].Procedure + "\n");
        }
        Console.WriteLine(errorMessages.ToString());
    }

    Console.ReadKey();
}
```

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/dbexception.png" alt="Image" width="100%" />
</p>
 

A classe System.Data.Common.DbException é a classe pai de SqlException e outras três classes que retornam informações semelhantes para outros tipos de banco de dados. A lista a seguir resume as outras três classes filho DbException filho:
- **System.Data.Odbc.OdbcException**: erros nos bancos de dados ODBC
- **System.Data.OleDb.OleDbException**: erros nos bancos de dados OLE DB
- **System.Data.OracleClient.OracleException**: erros nos bancos de dados Oracle

Todas essas classes fornecem uma propriedade Message que fornece informações sobre a exceção, embora não forneçam as propriedades Class, LineNumber, Number e Procedure fornecidas pela classe SqlException.

Além dos erros específicos do provedor, .NET Framework tipos de provedor de dados podem gerar .NET Framework exceções como System. OutOfMemoryexception e System. Threading. ThreadAbortException. A recuperação dessas exceções pode não ser possível.

Entrada inadequada pode fazer com que um .NET Framework tipo de provedor de dados gere uma exceção como System. ArgumentException ou System. IndexOutOfRangeException. Chamar um método na hora errada pode gerar System. InvalidOperationException.

Portanto, em geral, grave um manipulador de exceção que captura quaisquer exceções específicas de provedor, bem como exceções da Common Language Runtime. Eles podem ser dispostos em camadas da seguinte maneira:

```csharp
try
{
    // code here  
}
catch (SqlException odbcEx)
{
    // Handle more specific SqlException exception here.  
}
catch (Exception ex)
{
    // Handle generic ones here.  
}
```


OU

```csharp
try
{
    // code here  
}
catch (Exception ex)
{
    if (ex is SqlException)
    {
        // Handle more specific SqlException exception here.  
    }
    else
    {
        // Handle generic ones here.  
    }
}

```

### Exceções de Overflow

Por padrão, um programa C# não lança uma exceção se uma operação aritmética causar um estouro de número inteiro. Se os operandos são integrais ou decimais, o programa descarta qualquer bit extra, retorna um resultado truncado e continua em execução como se nada tivesse dado errado. Nesse caso, você pode não estar ciente de que o resultado é sem sentido.
Você pode fazer o programa lançar uma OverflowException usando um bloco checked/unchecked ou usando a caixa de diálogo Configurações avançadas de compilação. 

A palavra-chave checked adiciona exceções em estouros de número e erros podem ser evitados capturando o estouro mais cedo. Com unchecked, é o inverso, ele especifica que o estouro é um resultado aceitável de uma operação e nenhuma exceção é lançada. No exemplo abaixo, o tipo das variáveis é short, que não pode exceder o valor 32767. O programa incrementa o short e causa Overflow na variável estoura mas não em naoestoura, que retornaria um valor incorreto.

```csharp
// The first short will overflow after the second short does.
short estoura = 0;
short naoestoura = 100;
try
{
    //
    // Keep incrementing the shorts until an exception is thrown.
    // ... This is terrible program design.
    //
    while (true)
    {
        checked
        {
            estoura++;
        }
        unchecked
        {
            naoestoura++;
        }
    }
}
catch (OverflowException)
{
    Console.WriteLine("OverflowException em estoura++.");
    // Display the value of the shorts when overflow exception occurs.
    Console.WriteLine(estoura);  //  32767, valor mácimo de um short
    Console.WriteLine(naoestoura);  // -32669
}
```


De fato, o overflow de float e double nunca gera uma exceção, mas simplesmente retorna um valor especial de +/- Infinity. Por outro lado, para o tipo decimal, as palavras-chave checked/unchecked também são ignoradas, mas o excesso sempre gera uma OverflowException.

Quando uma operação de ponto flutuante causar um overflow(+) ou underflow(-) ou se produzir o valor especial NaN (que significa "não é um número") os tipos de ponto flutuante definem as propriedades estáticas PositiveInfinity, NegativeInfinity e NaN. Se você tentar colocar dentro de um número flutuante um número maior que float.MaxValue, será " IsInfinity". Você pode comparar uma variável de ponto flutuante com os valores PositiveInfinity e NegativeInfinity. Em vez de tentar comparar resultados com valores especiais, é melhor usar os métodos do tipo para determinar se uma variável possui um desses valores especiais. A tabela abaixo descreve esses métodos.

|     Método                |     Descrição          |
|---------------------------|----------------|
|     IsInfinity            |     Retorna true se o   valor for PositiveInfinity ou NegativeInfinity    |
|     IsNaN                 |     Retorna true se o   valor for NaN                                     |
|     IsNegativeInfinity    |     Retorna true se o   valor for NegativeInfinity                        |
|     IsPositiveInfinity    |     Retorna true se o   valor for PositiveInfinity                        |

No entanto, se você comparar uma variável com NaN, o resultado será sempre falso. (Mesmo float.NaN == float.NaN retorna false). Um forma correta de fazer esta comparação seria como aseguir:

```csharp
var zero = 0.0f;
// This will return true.
if (Single.IsNaN(0 / zero))
{
    Console.WriteLine("Single.IsNan() can determine whether a value is not-a-number.");
}


// This will equal Infinity.
Console.WriteLine("Infinity plus 10.0 equals {0}.", (Single.PositiveInfinity + 10.0).ToString());

// This will return true.
Console.WriteLine("IsNegativeInfinity(-5.0F / 0) == {0}.", Single.IsNegativeInfinity(-5.0F / 0) ? "true" : "false");
```


O uso dos métodos de valor especial listados na tabela facilita a compreensão e a proteção do código, caso os valores especiais, como PositiveInfinity, sejam alterados em alguma versão posterior do .NET, por exemplo, se o tipo de dados flutuante passar para 64 bits.

### Lançando Exceções (Throwing Exceptions)

Quando você deseja gerar um erro, primeiro precisa criar uma nova instância de uma exceção. Em C#, um objeto de exceção pode ser explicitamente lançado do código usando a palavra-chave throw. Um programador deve lançar uma exceção do código se uma ou mais das seguintes condições forem verdadeiras:
1.	Quando o método não completa sua funcionalidade definida, por exemplo, Parâmetros possui valores nulos etc.
2.	Quando uma operação inválida estiver em execução, por exemplo, tentando gravar em um arquivo somente leitura, etc.

Depois disso, o tempo de execução começará a procurar catch e, finalmente, os blocos. Se esse método interagir com o usuário, ele poderá exibir uma mensagem para informar ao usuário sobre o problema. O código abaixo mostra como você pode lançar uma exceção ArgumentNullException.

```csharp
public static string OpenAndParse(string fileName)
{
    if (string.IsNullOrWhiteSpace(fileName))
        throw new ArgumentNullException("fileName", "Filename is required");
    return File.ReadAllText(fileName);
}

string fileName = Console.ReadLine();
try
{
    OpenAndParse(fileName);
}
catch (ArgumentNullException e)
{
    Console.WriteLine($"Erro {e.Message}");
}
catch (Exception e)
{
    Console.WriteLine("Message: {0}", e.Message);
    Console.WriteLine("StackTrace: {0}", e.StackTrace);
    Console.WriteLine("ExceptionType: {0}", e.GetType());
}
finally
{
    Console.WriteLine("Program complete.");
    Console.ReadLine();
}
```

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/programcomplete.png" alt="Image" width="400px" />
</p>


No entanto, geralmente um método não deve interagir diretamente com o usuário. Por exemplo, se você estiver escrevendo uma biblioteca de ferramentas que serão chamadas por outros métodos, é provável que seus métodos não interajam diretamente com o usuário. Em vez disso, esses métodos devem lançar exceções próprias para informar o código de chamada que deu errado e, em seguida, deixar esse código lidar com o problema. Esse código pode exibir uma mensagem para o usuário ou pode resolver o problema sem incomodar o usuário. A se definir uma estratégia de excessão os seguintes quesitos devem ser consideradas:
- Quais exceções seu método deve capturar
- Quais exceções ele deve ignorar 
- Quais exceções ele deve lançar 

### Usando exceções e valores de retorno

Um método pode executar alguma ação e, em seguida, retornar informações ao código de chamada através de um valor de retorno ou através de parâmetros de saída. As exceções fornecem um método para mais uma maneira de se comunicar com o código de chamada. Uma exceção informa ao programa que algo de excepcional aconteceu e que o método pode não ter concluído a tarefa que estava executando.

Há alguma discussão na Internet sobre quando um método deve retornar informações através de um valor ou parâmetros de retorno e quando deve retornar informações através de uma exceção. A maioria dos desenvolvedores concorda que as informações normais de status devem ser retornadas através de um valor de retorno e que exceções devem ser usadas apenas quando houver um erro.

A melhor maneira de decidir se deseja usar uma exceção é perguntar se o código de chamada deve ter permissão para ignorar o status do método. Se um método retornar informações de status através de seu valor de retorno, o código de chamada poderá ignorá-las. Se o método lançar uma exceção, o código de chamada deverá incluir um bloco trycatch para manipular a exceção explicitamente. Por exemplo, considere o seguinte método que retorna o fatorial de um número:

```csharp
private long Factorial(long n)
{
    // Make sure n >= 0.
    if (n < 0) return 0;
    checked
    {
        try
        {
            long result = 1;
            for (long i = 2; i <= n; i++) result *= i;
            return result;
        }
        catch
        {
            return 0;
        }
    }
}
```


Há dois problemas com esta abordagem. Primeiro, o código de chamada pode ignorar o erro e tratar o valor 0 como fatorial de um número, fornecendo um resultado incorreto. Se o valor for usado em um cálculo complexo, o erro poderá ser incorporado no cálculo. O programa produziria um resultado incorreto que pode ser difícil de reparar e corrigir posteriormente.

O segundo problema é que o código de chamada não pode dizer o que deu errado. O valor de retorno 0 não indica se o parâmetro de entrada foi menor que 0 ou se houve um estouro de número inteiro. Você pode usar vários valores de retorno; portanto, 0 significa que o parâmetro era menor que 0 e –1 significa um excesso de número inteiro, mas isso apenas cria mais valores de status que o código de chamada pode ignorar.

Uma solução melhor é lançar exceções apropriadas quando apropriado. A seguinte versão do método fatorial, mostrada anteriormente neste capítulo, usa exceções:

```csharp
private long Factorial_Checked(long n)
{
    // Make sure n >= 0.
    if (n < 0) throw new ArgumentOutOfRangeException(
    "n", "The number n must be at least 0 to calculate n!");
    checked
    {
        long result = 1;
        for (long i = 2; i <= n; i++) result *= i;
        return result;
    }
}
```


Se o parâmetro for menor que zero, o código emitirá uma exceção. Como os cálculos são colocados em um bloco checked, se causarem um integer overflow, eles lançarão uma OverflowException.
Você não deve tentar reutilizar objetos de exceção. Cada vez que você lança uma exceção, deve criar uma nova, especialmente ao trabalhar em um ambiente multithread, o rastreamento de pilha da sua exceção pode ser alterado por outro thread. Ao capturar uma exceção, você pode optar por repetir a exceção. Você tem três maneiras de fazer isso:
1.	**Use throw sem um identificador**
2.	**Use throw com a exceção original**
3.	**Use throw com uma nova exceção**
4.	**Método ExceptionDispatchInfo.Throw**

### Use throw sem um identificador

Reproduz novamente a exceção sem modificar a pilha de chamadas. Essa opção deve ser usada quando você não deseja modificações na exceção. O código abaixo mostra um exemplo de uso desse mecanismo.

```csharp
[Conditional("DEBUG")]
private static void Log(Exception logEx)
{
    Debug.WriteLine("Debug Log Message: {0}", logEx.Message);
    Debug.WriteLine("Debug Log StackTrace: {0}", logEx.StackTrace);
    Debug.WriteLine("ExceptionType: {0}", e.GetType());
}

public static void Rethrowing_JustThrow(string fileName)
{
    try
    {
        OpenAndParse(fileName);
    }
    catch (Exception logEx)
    {
        Log(logEx);
        throw; // rethrow the original exception
    }
}

public static void Main(string[] args)
{
    string fileName = Console.ReadLine();

    try
    {
        Rethrowing_JustThrow(fileName);
    }
    catch (Exception e)
    {
        Console.WriteLine("Message: {0}", e.Message);
        Console.WriteLine("StackTrace: {0}", e.StackTrace);
        Console.WriteLine("ExceptionType: {0}", e.GetType());
    }
    finally
    {
        Console.WriteLine("Program complete.");
        Console.ReadLine();
    }
}
```

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/finally.png" alt="Image" width="100%" />
</p>


<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/justthrow.png" alt="Image" width="100%" />
</p>


### Use throw com a exceção original

Esta opção redefine a pilha de chamadas para o local atual no código. Portanto, você não pode ver de onde veio a exceção e é mais difícil depurar o erro. A nova versão lança explicitamente o mesmo objeto de exceção que o bloco try-catch apanhado. Quando o código lança uma exceção dessa maneira, a pilha de chamadas da exceção é redefinida para o local atual, para que se refira à linha de código que contém a instrução throw. Isso pode enganar todos os programadores que tentam localizar um problema, fazendo-os olhar para a linha de código errada. A situação é ainda pior se a linha de código que lançou a exceção estiver dentro de outro método chamado por este. Se você repetir a exceção dessa maneira, o fato de o erro estar em outro método será perdido.

```csharp
private static void Rethrowing_OriginalException(string fileName)
{
    try
    {
        OpenAndParse(fileName);
    }
    catch (Exception logEx)
    {
        Log(logEx);
        throw logEx;
    }
}

```

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/logex.png" alt="Image" width="100%" />
</p>


<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/logexlinha.png" alt="Image" width="100%" />
</p>

### Use throw com uma nova exceção

Uma outra maneira de preservar as informações de rastreamento da pilha da exceção original na repetição da reprodução é agrupar a exceção original com outra exceção. Esta opção pode ser útil quando você deseja gerar outra exceção para o chamador do seu código, como esta:

```csharp
private static void Rethrowing_NewException(string fileName)
{
    try
    {
        OpenAndParse(fileName);
    }
    catch (Exception logEx)
    {
        Log(logEx);
        throw new Exception("Rethrown", logEx);
    }
}
```

Diga, por exemplo, que você está trabalhando em um aplicativo de pedidos. Quando um usuário faz um pedido, você o coloca imediatamente em uma fila de mensagens para que outro aplicativo possa processá-lo. Quando ocorre um erro interno na fila de mensagens, uma exceção do tipo MessageQueueException é gerada. Para os usuários do seu aplicativo de pedidos, essa exceção não faz sentido. Eles não conhecem o funcionamento interno do seu módulo e não entendem de onde vem o erro na fila de mensagens.

Em vez disso, você pode lançar outra exceção, algo como uma OrderProcessingException personalizada e definir a InnerException como a exceção original. Em OrderProcessingException, você pode colocar informações extras para o usuário do seu código colocar o erro no contexto e ajudá-lo a resolvê-lo. O código abaico mostra um exemplo. A exceção original é preservada, incluindo o rastreamento de pilha, e uma nova exceção com informações extras é adicionada.

```csharp
[Serializable]
public class OrderProcessingException : Exception, ISerializable
{
    public int OrderId { get; }

    public OrderProcessingException(string message, Exception innerException, int orderId)
        : base(message, innerException)
    {
        OrderId = orderId;
        this.HelpLink = "http://www.mydomain.com/infoaboutexception\u201d";
    }
}

private static void Rethrowing_AnotherNewException(string fileName)
{
    try
    {
        OpenAndParse(fileName);
    }
    catch (MessageQueueException ex)
    {
        throw new OrderProcessingException("Error while processing order", ex, ex.ErrorCode);
    }
}

```
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/rethrown.png" alt="Image" width="100%" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/rethrownlinha.png" alt="Image" width="100%" />
</p>


Certifique-se de não perca nenhum detalhe de exceção ao repetir uma exceção. Lance uma nova exceção que aponte para a original quando você desejar adicionar informações extras; caso contrário, use a palavra-chave throw sem um identificador para preservar os detalhes da exceção original.

### Método ExceptionDispatchInfo.Throw

No C# 5, uma nova opção é adicionada para relançar uma exceção. Você pode usar o método ExceptionDispatchInfo.Throw, que pode ser encontrado no espaço para nome System.Runtime.ExceptionServices. Este método pode ser usado para lançar uma exceção e preservar o rastreamento de pilha original. Você pode usar esse método mesmo fora de um bloco catch, como mostra a abaixo.

```csharp
private static void Rethrowing_CaptureThrow(string fileName)
{
    try
    {
        OpenAndParse(fileName);
    }
    catch (Exception ex)
    {
        Log(ex);
        ExceptionDispatchInfo.Capture(ex).Throw();
    }
}

```

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/dispatchinfo.png" alt="Image" width="100%" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/dispatchinfolinha.png" alt="Image" width="100%" />
</p>


Ao examinar o rastreamento de pilha, você vê esta linha, que mostra onde o rastreamento de pilha de exceção original termina e o ExceptionDispatchInfo.Throw é usado:

```csharp
--- Fim do rastreio de pilha do local anterior onde a exceção foi gerada ---
```


Esse recurso pode ser usado quando você deseja capturar uma exceção em um segmento e lançá-lo em outro segmento. Usando a classe ExceptionDispatchInfo, você pode mover os dados de exceção entre os threads e lançá-los. O .NET Framework usa isso ao lidar com o recurso assíncrono / aguardado adicionado no C# 5. Uma exceção lançada em um encadeamento assíncrono será capturada e retrocedida no encadeamento em execução.

Em geral, no .Net é desaconselhado fortemente o uso de throw ex para refazer a exceção em um bloco catch, pois destrói as informações sobre onde a exceção foi lançada originalmente e definitivamente causará frustração ao olhar para os logs e tentar descobrir fora o que tinha acontecido. Com o .NET Framework 4.5 e superior, eu sempre usava ExceptionDispatchInfo para retroceder, pois fornece a imagem mais completa dos eventos que aconteceram. Nas versões da estrutura inferiores a 4,5, eu usaria o throw como a maneira mais simples de rever novamente e manter as informações sobre a origem da exceção. O agrupamento da exceção por outra exceção para manter as informações sobre o método que levou à exceção simplesmente não vale a pena.

### Criando exceções personalizadas

Depois que a exceção for lançada, se possível, você deve lançar uma das classes de exceção definidas pelo .NET Framework. As classes de exceção predefinidas têm significados específicos; portanto, se você usar uma, outros desenvolvedores terão uma boa idéia do que a exceção representa. Mas há situações em que você deseja usar uma exceção personalizada. Isso é especialmente útil quando os desenvolvedores que trabalham com seu código estão cientes dessas exceções e podem tratá-las de uma maneira mais específica do que as exceções da estrutura.

Uma exceção personalizada deve herdar de System.Exception. Você precisa fornecer pelo menos um construtor sem parâmetros. Também é uma prática recomendada adicionar outros construtores: um que aceita uma string, outro que aceita uma string e uma exceção e outro para serialização. O código a seguir mostra uma classe InvalidException simples que fornece quatro construtores que usam parâmetros semelhantes aos usados pelos construtores definidos na classe Exception:

```csharp
[Serializable]
class InvalidProjectionException : Exception
{
    public int OrderId { get; }

    public InvalidProjectionException()
    : base() { }
    public InvalidProjectionException(string message)
    : base(message)
    {
        this.HelpLink = "http://www.mydomain.com/infoaboutexception\u201d";
    }

    public InvalidProjectionException(string message, Exception innerException)
: base(message, innerException)
    {
        this.HelpLink = "http://www.mydomain.com/infoaboutexception\u201d";
    }
    protected InvalidProjectionException(SerializationInfo info, StreamingContext context)
    : base(info, context)
    {
        OrderId = (int)info.GetValue("OrderId", typeof(int));
        this.HelpLink = "http://www.mydomain.com/infoaboutexception\u201d";
    }

    public void GetObjectData(SerializationInfo info, StreamingContext context)
    {
        info.AddValue("OrderId", OrderId, typeof(int));
    }
}

static void Main(string[] args)
{
    try
    {
        Show();
    }
    catch (InvalidProjectionException ex)
    {
        Console.WriteLine(ex.Message);
    }

    Console.ReadKey();
}
private static void Show()
{
    throw new InvalidProjectionException("It's a custom exception!");
}
```


Por convenção, você deve usar o sufixo Exception ao nomear todas as suas exceções personalizadas. Também é importante adicionar o atributo Serializable, que garante que sua exceção possa ser serializada e desserializada para cruzar os limites do AppDomain e funcione corretamente nos domínios de aplicativos (por exemplo, quando um serviço da Web retorna uma exceção). Cada um dos construtores simplesmente passa seus parâmetros para os construtores da classe base. Os tipos SerializationInfo e StreamingContext são definidos no namespace System.Runtime.Serialization. 

Ao criar sua exceção personalizada, você pode decidir quais dados extras você deseja armazenar. A exposição desses dados por meio de propriedades pode ajudar os usuários de sua exceção a inspecionar o que deu errado. Se a classe de exceção personalizada fornecer informações especializadas, adicione as propriedades apropriadas à classe e adicione construtores adicionais, se desejar.

A Microsoft costumava recomendar que você derivasse novas classes de exceção do ApplicationException, mas depois decidiu que isso adicionaria outro nível à hierarquia de exceções sem fornecer nenhum benefício real. Você nunca deve herdar de System.ApplicationException. A idéia original era que todas as exceções de tempo de execução do C# fossem herdadas de System.Exception e todas as exceções personalizadas de System.ApplicationException. No entanto, como o .NET Framework não segue esse padrão, a classe se tornou inútil e perdeu seu significado. Não importa se você deriva novas classes de exceção de Exception ou ApplicationException, mas provavelmente vale a pena usar Exception para ser consistente com outros desenvolvedores que seguem as recomendações da Microsoft.

### Classe  NetworkException/TransactionException

### ??????????????????


### Classe  CommunicationException 

Em clientes WCF, as falhas de SOAP que ocorrem durante a comunicação que são de interesse para aplicativos cliente são geradas como exceções gerenciadas. As exceções que podem ocorrer durante a execução de aplicativos que usam o modelo de programação de cliente do Windows Communication Foundation (WCF) são:
- **Exceções Inesperadas**: normalmente, não há uma maneira útil de lidar com erros inesperados, portanto, normalmente você não deve capturá-los ao chamar um método de comunicação do cliente WCF. Incluem falhas catastróficas como OutOfMemoryException e erros de programação como ArgumentNullException ou InvalidOperationException .
- **Exceções Esperadas**: indicam um problema durante a comunicação que pode ser manipulada com segurança anulando o cliente WCF e relatando uma falha de comunicação. Como fatores externos podem causar esses erros em qualquer aplicativo, os aplicativos corretos devem capturar essas exceções e recuperar quando ocorrerem. Os aplicativos WCF incluem exceções dos dois tipos a seguir como resultado da comunicação.
1.	**TimeoutException**: são emitidos quando uma operação excede o período de tempo limite especificado.
2.	**CommunicationException**: são lançados quando há alguma condição de erro de comunicação recuperável no serviço ou no cliente. A CommunicationException classe tem dois tipos derivados importantes: 
    - ```**FaultException**```: são geradas quando um ouvinte recebe uma falha de SOAP que não é esperada ou especificada no contrato de operação; Geralmente isso ocorre quando o aplicativo está sendo depurado e o serviço tem a ServiceDebugBehavior.IncludeExceptionDetailInFaults propriedade definida como true . 
    - ```**FaultException<TDetail>**``` : tipo genérico, são geradas no cliente quando uma falha de SOAP especificada no contrato de operação é recebida em resposta a uma operação bidirecional (ou seja, um método com atributo OperationContractAttribute com IsOneWay definido como false ). 
Como ```FaultException<TDetail>``` deriva de, FaultException e FaultException deriva de CommunicationException , é importante capturar essas exceções na ordem correta. Se, por exemplo, você tiver um bloco try/catch no qual você captura primeiro CommunicationException , todas as falhas de SOAP especificadas e não especificadas serão tratadas lá; quaisquer blocos catch subsequentes para manipular uma ```FaultException<TDetail>``` exceção personalizada nunca serão invocados. Portanto, para impedir que o manipulador de CommunicationException genérico detecte esses tipos de exceção mais específicos, Capture essas exceções antes de manipular CommunicationException.


### ?????????????????? Exemplo



### Classe TimeoutException 

A classe TimeoutException pode especificar uma mensagem para descrever a origem da exceção. Quando um método gera essa exceção, a mensagem é geralmente "o tempo limite fornecido expirou e a operação não foi concluída". A exceção é gerada quando o tempo alocado para um processo ou uma operação tiver expirado.

Essa classe é usada, por exemplo, pelo membro WaitForStatus da classe ServiceController. A operação que pode gerar a exceção é uma alteração da propriedade de Status do serviço (por exemplo, de Paused para ContinuePending).

O exemplo de código a seguir demonstra o uso de TimeoutException em conjunto com membros da classe System.IO.Ports.SerialPort.

```csharp
string input;
try
{
    // Set the COM1 serial port to speed = 4800 baud, parity = odd,
    // data bits = 8, stop bits = 1.
    SerialPort sp = new SerialPort("COM1", 4800, Parity.Odd, 8, StopBits.One);
    // Timeout after 2 seconds.
    sp.ReadTimeout = 2000;
    sp.Open();

    // Read until either the default newline termination string
    // is detected or the read operation times out.
    input = sp.ReadLine();

    sp.Close();

    // Echo the input.
    Console.WriteLine(input);
}
catch (TimeoutException e)
{
    Console.WriteLine(e);
}
```


### Classe AggregateException

Exceções no .NET são o mecanismo fundamental pelo qual erros e outras condições excepcionais são comunicados. Com base no modelo de manipulação de exceção estruturada (SEH) do Windows, apenas uma exceção do .NET pode estar "em andamento" a qualquer momento em qualquer thread específico, afinal, uma operação normalmente gera apenas uma exceção e, portanto, no código seqüencial que escrevemos na maioria das vezes, precisamos nos preocupar com apenas uma exceção por vez. 

AggregateException é usado para consolidar várias falhas em um único objeto de exceção rethrowável. Ele é usado extensivamente, mas não se limita a,  na TPL (biblioteca paralela de tarefas) e no Parallel LINQ (PLINQ) qunado ocorrem alguma exceção. O .NET Framework lida com isso agregando todas as exceções em um AggregateException. Esta exceção expõe uma lista de todas as exceções que ocorreram durante a execução paralela. O exemplo abaixo mostra como você pode lidar com isso.

```csharp
public static bool IsEven(int i)
{
    if (i % 10 == 0) throw new ArgumentException("i");
    return i % 2 == 0;
}

var numbers = Enumerable.Range(0, 20);
try
{
    var parallelResult = numbers.AsParallel().Where(i => IsEven(i));
    parallelResult.ForAll(e => Console.WriteLine(e));
}
catch (AggregateException e)
{
    Console.WriteLine("There where {0} exceptions", e.InnerExceptions.Count);
}
```


Quando estamos fazendo o tratamento de exceção em um determinado programa, pode ser interressante primeiro classifica-los em  quatro tipos:
- **Exceções fatais**: não são sua culpa, você não pode evitá-las e não pode limpar sensivelmente delas. Elas quase sempre acontecem porque o processo está profundamente doente e está prestes a ser eliminado de sua miséria. Falta de memória, encadeamento interrompido e assim por diante. Não há absolutamente nenhum sentido em capturá-los, porque nada que seu código de usuário insignificante possa fazer resolverá o problema. Apenas deixe seus blocos "finalmente" correrem e espere o melhor.
- **Exceções desordenadas**: são sua própria falha, você poderia tê-las evitado e, portanto, são erros no seu código. Você não deve pegá-los; isso é ocultar um bug no seu código. Em vez disso, você deve escrever seu código para que a exceção não possa ocorrer em primeiro lugar e, portanto, não precise ser detectada. Esse argumento é nulo, o tipo de conversão é ruim, o índice está fora do intervalo, você está tentando dividir por zero - todos esses problemas que você poderia ter evitado com muita facilidade em primeiro lugar, portanto, evite a bagunça em primeiro lugar ao invés de tentar limpá-lo.
- **Exceções irritantes**: são o resultado de decisões infelizes de design. As exceções irritantes são lançadas em uma circunstância completamente não excepcional e, portanto, devem ser capturadas e manipuladas o tempo todo. O exemplo clássico de uma exceção irritante é Int32.Parse, que lança se você der uma string que não possa ser analisada como um número inteiro. Mas o caso de uso de 99% para esse método está transformando as seqüências de caracteres inseridas pelo usuário, o que pode ser algo antigo e, portanto, não é de forma alguma excepcional que a análise falhe. Pior, não há como o chamador determinar antecipadamente se o argumento é ruim sem implementar o método inteiro, caso em que não precisaria chamá-lo em primeiro lugar. Essa infeliz decisão de design foi tão irritante é claro que a equipe de estruturas implementou o TryParse logo em seguida, o que faz a coisa certa. Você precisa capturar exceções irritantes, mas fazê-lo é irritante. Tente nunca escrever uma biblioteca que gere uma exceção irritante.
- **Exceções exógenas**: parecem ser um pouco como exceções irritantes, exceto que elas não são o resultado de escolhas infelizes de design. Em vez disso, são o resultado de realidades externas desarrumadas que afetam sua lógica bonita e nítida do programa. Considere este código pseudo-C #, por exemplo:

```csharp
var filename = @"C:\DummyFile.txt";
try
{      
    using (FileStream fs = File.Open(filename, FileMode.OpenOrCreate))
    {
        // Blah blah blah
    }
}
catch (FileNotFoundException)
{
    // Handle filename not found
}
```


Se eliminássemos o estrutura try-catch  poderíamos ter uma situação de "condição de corrida". Algum outro processo poderia ter excluído, bloqueado, movido ou alterado as permissões do arquivo entre o FileExists e o OpenFile.

```csharp
if (!File.Exists(filename)) ;
// Handle filename not found
else
{
    using (FileStream fs = File.Open(filename, FileMode.OpenOrCreate))
    {
        // Blah blah blah
    }
}
```


Podemos ser mais sofisticados? E se bloquearmos o arquivo com um lock? Isso não ajuda. A mídia pode ter sido removida da unidade, a rede pode ter caído. Você precisa capturar uma exceção exógena, porque sempre pode acontecer, por mais que você tente evitá-la; é uma condição exógena fora do seu controle. Entao, para resumir:
- Não pegue exceções fatais; nada que você possa fazer sobre eles, e tentar geralmente piora as coisas.
- Corrija seu código para que ele nunca desencadeie uma exceção irracional - uma exceção "índice fora do intervalo" nunca deve ocorrer no código de produção.
- Evite irritar exceções sempre que possível chamando as versões "Try" desses métodos irritantes que geram circunstâncias não excepcionais. Se você não puder evitar chamar um método vexatório, pegue suas exceções vexatórias.
- Sempre lide com exceções que indicam condições exógenas inesperadas; geralmente não vale a pena nem é prático antecipar todas as falhas possíveis. Apenas tente a operação e esteja preparado para lidar com a exceção.

**Sumário**
- Exceção é um erro que ocorre no tempo de execução e pode interromper a execução de um aplicativo.
- Os blocos try-catch-finalmente são úteis para lidar com as exceções normalmente.
- Programaticamente, uma exceção pode ser lançada usando uma palavra-chave throw.
- Um personalizado pode ser criado herdando a classe Exception.
- Expressão regular é útil para validar os valores grandes de cadeias com certos padrões.

