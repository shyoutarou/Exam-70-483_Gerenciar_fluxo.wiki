# GERENCIAR FLUXO DE PROGRAMA (25–30%)

## Processamento multithreading e assíncrono 
- **Usar a biblioteca Task Parallel, incluindo o Parallel.For method, PLINQ, Tasks; gerar threads usando ThreadPool; desbloquear a UI; usar palavras-chave async e await; gerenciar dados usando coleções simultâneas**

### ASYNCHRONOUS PROGRAMMING

Os primeiros computadores foram criados seguindo um design lógico chamado “arquitetura von Newmann”, desenvolvido por John von Newmann e outros matemáticos em 1945. Segundo esse design, um computador deve ter uma unidade de processamento, uma unidade de controle, memória e um sistema de entrada e saída (IO). A unidade de processamento e a unidade de controle formam a unidade central de processamento (CPU). Como o design tinha apenas uma unidade de processamento, os programas que precisavam ser escritos para esse tipo de design eram seqüenciais e a maioria das linguagens de programação foi criada para ser usada de maneira sequencial, prática ainda usada nas linguagens de programação atuais, incluindo C#. A maior desvantagem de criar esses aplicativos é que, sempre que seu aplicativo precisava esperar que algo acontecesse, todo o sistema congelava, criando uma experiência do usuário muito desagradável. 

Em 1967, Gordon Moore observou que o número de transistores que podem ser ajustados na mesma superfície em um chip de silício está dobrando a cada dois anos. Hoje, essa duplicação acontece a cada um ano e meio. Até 2005, isso se traduzia em várias melhorias, como dobrar a frequência e a velocidade de processamento, dobrar a capacidade, reduzir o tamanho do chip pela metade e assim por diante. Em 2005, a frequência em que uma CPU poderia operar atingiu um platô. Embora os fabricantes de hardware ainda possam seguir a lei de Moore, a frequência não pode ser aumentada sem grandes implicações, principalmente devido ao enorme calor gerado pelo processador, e esse calor precisava ser resolvido. Portanto, para se beneficiar ainda do avanço tecnológico descrito pela lei de Moore, o fabricante de hardware começou a fornecer mais unidades de processamento por processador, conhecidas como núcleos, em vez de aumentar a velocidade. Os desenvolvedores agora enfrentam o maior desafio de suas carreiras, porque muitos estão acostumados a pensar e desenvolver aplicativos para máquinas que possuem apenas um núcleo. Felizmente, a Microsoft já percebeu isso, então criou novas bibliotecas e introduziu novos paradigmas no C# para que a vida pudesse ser mais fácil. Threads foram introduzidos para minimizar esse tipo de problema

### MPROCESSING > MPROGRAMMING > MTASKING > MTHREADING
MULTIPROCESSAMENTO  

Multi processamento é quando um computador utiliza vários processadores para realizar uma tarefa, processo ou programa simultaneamente.Assim, a tarefa pode ser executada em paralelo. Diminui o tempo de computação. Exemplo: Ao criar um arquivo, o computador usa a hora e a data como padrão.

### MULTIPROGRAMAÇÃO

É usado em sistemas operacionais em lote para reduzir o desperdício da CPU, por alternância de contexto de processo. Através de paralelismo lógico e de quantização de tempo (timesharing) a técnica de multiprogramação permite executar várias tarefa/programa/trabalho/processo ao mesmo tempo. 
- **Processo**>> Execução de um programa, dinâmica e efêmera (requer mais ou menos recursos, altera estado na execução).
- **Programa**>> Entidade estática (Guardado na memória como arquivo comum) e permanente.

Apenas um programa por vez é capaz de obter a CPU para executar suas instruções, enquanto todos os outros estão esperando a sua vez. Assim, quando termina a sua execução (isto é, no estado de execução) e espera pelo estado periférico (isto é, estado de espera) o sistema operacional seleciona um trabalho a partir do pool de trabalho e inicia sua execução de acordo com um algoritmo de agendamento; quando esse trabalho precisa esperar por operações I/O, a CPU carrega e trabalha em outra tarefa que não está esperando por I/O e pronta para o processo. 

Isso está em contraste com a multitarefa, em que cada tarefa recebe um intervalo de tempo (também chamado Quantum) para sua execução.Tanto a multiprogramação como a tarefa são o mesmo conceito de tarefa de comutação no processador, a diferença está no conceito e na razão da comutação.

Ter um processador significava que apenas um thread poderia ser executado a qualquer momento. Isso pode ser alcançado de duas maneiras diferentes:

Todos os algoritmos classificam os processos em estados: Iniciando, Pronto, Executando, Entrada/Saída e Terminado. Ter um processador significava que apenas um thread poderia ser executado a qualquer momento. Isso pode ser alcançado de duas maneiras diferentes:
1.	**Preemptivo**>> Gentil, respeita prioridade de processos. O sistema operacional possui um componente chamado agendador que garante que nenhum thread monopolize a CPU. É assim que o Windows é implementado.
2.	**Não preemptivo**>> não respeito FIFO ou SJF(Shortest Job First). todo thread deve abrir mão do controle para que outro thread possa ser executado.

Os algoritmos comuns de escalonamento de sistemas em lote incluem: 

| Escalonamento | Descrição | 
|:----------|------|
| FIFO(First In, first Out) <br> FCFS (First Come, first Served) | Onde o primeiro que chega será o primeiro a ser executado | 
| SJF (Shortest Job First)  |  Onde o menor processo ganhará a CPU. |
| SRT (Shortest Remaining Time)  |  Neste algoritmo é escolhido o processo que possua o menor tempo restante, mesmo que esse processo chegue à metade de uma operação, se o processo novo for menor ele será executado primeiro. | 
| Algoritmo Loteria | O Sistema Operacional distribui tokens (fichas), numerados entre os processos, para o escalonamento é sorteado um numero aleatório para que o processo ganhe a vez na CPU, processos com mais tokens têm mais chance de receber antes a CPU | 
| Algoritmo de Prioridade  |  Cada processo no estado de pronto recebe uma prioridade, os processos com maiores prioridades são executados primeiro. |
| Escalonamento garantido  |  Se houver N usuários ativos na rede, cada um vai receber em torno de 1/N da capacidade de processamento que um usuário usou para todos os seus processos desde o momento em que tal usuário tornou-se ativo. | 
| Round-Robin | Nesse escalonamento o sistema operacional possui um timer, chamado de quantum, onde todos os processos ganham o mesmo valor de quantum para rodarem na CPU, depois que o quantum acaba e o processo não terminou, ocorre uma preempção e o processo é inserido no fim da fila. Com exceção do algoritmo RR, FIFO e garantido, todos os outros sofrem do problema de Inanição (starvation), preemptivo; | 
| Múltiplas Filas | São usadas várias filas de processos prontos para executar, cada processo é colocado em uma fila, e cada fila tem uma política de escalonamento própria. | 
| Algoritmo Fair-Share  |  	O escalonamento é feito considerando o dono dos processos, onde cada usuário recebe uma fração da CPU e processos são escalonados procurando garantir essa fração. Se um usuário A possui mais processos que um usuário B e os dois têm a mesma prioridade, os processos de A serão mais demorados que os do B. |

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/runrun.png" alt="Image" width="400px" />
</p>

Exemplo : Executar um navegador(chrome, Firefox) e enviar um e-mail e executar aplicativo do sistema (MS Word, calculadora ou Excel simultaneamente.

### MULTITASKING

Isto é basicamente multiprogramação no contexto de um ambiente interativo single-user ou máquina com um único processador, em que o sistema operacional alterna entre várias tarefas (programa, processo, threads) na memória principal. No sistema multitarefa, também chamado de compartilhamento de tempo, a CPU alterna de uma tarefa para a próxima tarefa (compartilhando recursos comuns, como CPU e memória) tão rapidamente que aparece como todas as tarefas estão sendo executadas ao mesmo tempo. Ou eja, em hardwares equipados com uma única CPU, cada thread é processada de forma aparentemente simultânea, pois a mudança entre uma thread e outra é feita de forma tão rápida que para o utilizador, isso está acontecendo paralelamente. Em hardwares com múltiplos CPUs ou multi-cores, as threads são realizadas realmente de forma simultânea e paralela.

O conceito de multitarefa é bastante semelhante a multiprogramação, mas diferença é que, no multitarefa, o usuário está realmente envolvido com trabalhos diferentes de uma só vez, ou seja, a comutação entre os trabalhos/processos ocorre com tanta freqüência que os usuários podem interagir com cada programa enquanto ele é executado. 

Uma tarefa em um sistema multitarefa não é um programa aplicativo inteiro, mas pode se referir a um "thread de execução" quando um processo é dividido em subtarefas, multitarefa não implica paralelismo. Cada tarefa menor não rouba a CPU até que ela termine, eles compartilham uma pequena quantidade do tempo de CPU chamado Quantum. Os sistemas operacionais multiprogramação e multitarefa são sistemas de compartilhamento de tempo.

Algoritmos de escalonamento comuns usados para multitarefa são: Round-Robin, Priority Scheduling (várias filas), Shortest-Process-Next. 

Exemplo: ouvir música, jogar jogo, trabalhar no MS Word, Excel e outros aplicativos simultaneamente

### CRIANDO APLICAÇÕES RESPONSIVAS 

Menos de 20 anos atrás, a maioria dos sistemas operacionais de consumidor (SO) poderia executar um único processo com um thread de execução. (Um thread é a menor unidade de execução que pode ser agendada independentemente pelo sistema operacional.) Em um sistema operacional de Monothread, o computador executa apenas um aplicativo por vez. Normalmente, havia um intérprete de linha de comando que estava interpretando os comandos inseridos pelo usuário. Quando um comando foi inserido, o intérprete transferiu o controle para o processador para o aplicativo ao qual o comando estava se referindo. Quando o aplicativo foi concluído, ele transferiu o controle de volta para o intérprete. Se você pensar bem, isso faz muito sentido, considerando o fato de que você tinha apenas um thread. O maior problema era que o usuário podia sentir que o computador congelou quando um aplicativo fez uma das seguintes coisas:
- **Cálculos intensivos**: Quando seu aplicativo precisava fazer cálculos intensivos, não havia muito o que fazer, exceto usar um computador mais rápido para diminuir o tempo necessário para fazer o cálculo ou dividir o problema em outros menores e distribuí-lo por vários computadores, ambos com operações caras e, às vezes, pode levar mais tempo para fazer os cálculos.
- **Obter dados da E/S**: Quando seu aplicativo buscava dados da E/S, sua CPU aguardava a chegada dos dados, sem fazer nenhum processamento no enquanto isso. 

### Thread

Thread é a unidade de execução básica de um programa em execução. Nas versões atuais do Windows, cada aplicativo é executado em seu próprio processo. Um processo isola um aplicativo de outros aplicativos, fornecendo sua própria memória virtual e garantindo que diferentes processos não possam se influenciar. Cada processo é executado em seu próprio thread. Um thread é algo como uma CPU virtualizada. Se um aplicativo trava ou atinge um loop infinito, apenas o processo do aplicativo é afetado. A Thread é possui seu próprio contador de programa, conjunto do registrador, pilha mas compartilha o código, os dados e o arquivo do processo ao qual pertence, permitindo que um processo tenha vários threads ao mesmo tempo ativos no mesmo espaço de endereço.
- **Monothread**: Os sistemas que suportam uma única thread (em real execução), uma thread deve aguardar a conclusão de outra ação.
 
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/monothread.png" alt="Image" width="400px" />
</p>

- **Multithread**: os sistemas que suportam múltiplas threads;
o	Compartilham o ambiente de execução de um único processo
o	Em uma CPU de núcleo único, o processo alterna entre threads.
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/multithreadunico.png" alt="Image" width="400px" />
</p>
 
o	Em uma CPU com vários núcleos, os dois threads podem executar em paralelo
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/multithreadvarios.png" alt="Image" width="400px" />
</p>
 

Exemplo: O melhor exemplo de thread são as guias de um navegador. Se você tem 5 abas que estão sendo abertas e usadas, então o programa realmente cria 5 threads do programa (multi-threading).
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/firefox.png" alt="Image" width="400px" />
</p>

 

O agendador do Windows funciona da seguinte maneira:
1.	Cada thread recebe uma prioridade atribuída quando é criada. Um thread criado não é iniciado automaticamente; você tem que fazer isso.
2.	Quando um thread é iniciado, ele será adicionado a uma fila com todos os thread que podem ser executados.
3.	O planejador pega o thread com a maior prioridade na fila e começa a executá-lo.
4.	Se vários thread tiverem a mesma prioridade, o planejador os agendará em ordem circular (round robin).
5.	Quando o tempo alocado terminar, o planejador suspende o thread, adicionando-o no final da fila. Depois disso, ele pega um novo thread para executá-lo.
6.	Se não houver outro thread com prioridade mais alta que o recém-interrompido, esse thread será executado novamente.
7.	Quando um thread é bloqueado porque precisa aguardar uma operação de E/S ou por outros motivos, como bloqueio, o thread será removido da fila e outro thread será agendado para execução.
8.	Quando o motivo do bloqueio termina, o thread é adicionado novamente na fila para ter a chance de ser executado.
9.	Quando um thread termina o trabalho, o planejador pode escolher outro thread para executá-lo. 

Há um thread chamado processo ocioso do sistema que não faz nada, exceto manter o processador ocupado quando não há outro thread para executar. Esse processo de divisão do tempo cria a impressão de que seu sistema operacional pode executar vários aplicativos ao mesmo tempo, incluindo responder aos comandos da interface do usuário que você envia, como mover o mouse ou mover as janelas, etc. A seguir, é apresentada uma lista com alguns desses threads:
- **Garbage Collector thread**: Responsável pela coleta de lixo.
- **Finalizer thread**: responsável por executar o método Finalize de seus objetos.
- **Main thread**: responsável por executar o método do seu aplicativo principal.
- **UI thread**: se seu aplicativo for um aplicativo Windows Form, um aplicativo WPF ou um aplicativo de armazenamento do Windows, ele terá um thread dedicado para atualizar a interface do usuário

Exceto pelo Main Thread, todos os threads mencionados até agora são background threads. Ao criar um novo thread, você tem a opção de especificar se o thread deve ser um background threads. Quando o thread principal e todos os outros nonbackground threads de um aplicativo .NET terminam, o aplicativo .NET também termina. Com a chegada dos novos processadores multicore e de vários núcleos, os aplicativos escritos de maneira multithread serão inerentemente beneficiados por essas melhorias, enquanto os aplicativos gravados sequencialmente subutilizam os recursos disponíveis e fazem com que o usuário espere desnecessariamente.

Por padrão, um programa tem um thread chamado Main Thread. O thread principal inicia quando o controle entra no método Main e termina quando o método Main retorna. Um thread pode ser criado usando a classe System.Threading.Thread. Um thread pode ser manipulado apenas em um método. Por exemplo, MainThread precisa de um método Main para controlar o fluxo de um programa. Em um programa C#, um thread pode ser encontrado em qualquer um dos seguintes estados

| Estado | Descrição | 
|:----------|------|
| Não iniciado |O thread foi criado, mas ainda não iniciado | 
| Executando  | O thread está executando um programa |
| WaitSleepJoin | O thread está bloqueado devido ao método Wait, Sleep ou Join | 
| Suspenso  |  O thread está suspenso |
| Parado  |  O thread está parado, normalmente ou abortado | 

A propriedade ThreadState é útil para fins de diagnóstico, mas inadequada para sincronização, porque o estado de um thread pode mudar entre o teste do ThreadState e a atuação nessas informações.
  
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/threadstate.png" alt="Image" width="500px" />
</p>

### Usos e mau uso de thread

Multithreading tem muitos usos; aqui estão os mais comuns:
- **Manter uma interface de usuário responsiva**: Ao executar tarefas demoradas em um thread paralelo de "trabalhador", o thread principal da interface do usuário fica livre para continuar processando eventos de teclado e mouse.
- **Fazer uso eficiente de uma CPU bloqueada**: O multithreading é útil quando um thread aguarda uma resposta de outro computador ou peça de hardware. Enquanto um thread é bloqueado durante a execução da tarefa, outros threads podem tirar proveito do computador sem carga.
- **Programação paralela**: O código que executa cálculos intensivos pode ser executado mais rapidamente em computadores com vários núcleos ou multiprocessadores se a carga de trabalho for compartilhada entre vários threads em uma estratégia de “dividir e conquistar”.
- **Execução especulativa**: Em máquinas multicore, às vezes você pode melhorar o desempenho prevendo algo que talvez precise ser feito e, em seguida, com antecedência. O LINQPad usa essa técnica para acelerar a criação de novas consultas. Uma variação é executar vários algoritmos diferentes em paralelo que resolvem a mesma tarefa. Qualquer um que terminar primeiro "vence" - isso é eficaz quando você não pode saber antecipadamente qual algoritmo será executado mais rapidamente.
- **Permitir que as solicitações sejam processadas simultaneamente**: Em um servidor, as solicitações do cliente podem chegar simultaneamente e, portanto, precisam ser tratadas em paralelo (o .NET Framework cria threads para isso automaticamente se você usar ASP.NET, WCF, Serviços da Web ou Remoting). Isso também pode ser útil em um cliente (por exemplo, lidar com redes ponto a ponto - ou mesmo várias solicitações do usuário).

Com tecnologias como ASP.NET e WCF, você pode não estar ciente de que o multithreading está ocorrendo - a menos que você acesse dados compartilhados (talvez por meio de campos estáticos) sem o bloqueio apropriado, sem a segurança do thread.

Threads também tem efeitos colaterais. O maior é que o multithreading pode aumentar a complexidade. Ter muitos threads não cria por si só muita complexidade; mas sim a interação entre os threads (normalmente via dados compartilhados). Isso se aplica se a interação é intencional ou não e pode causar longos ciclos de desenvolvimento e uma suscetibilidade contínua a erros intermitentes e não reproduzíveis. Por esse motivo, vale a pena manter a interação no mínimo e seguir projetos simples sempre que possível. 

Uma boa estratégia é encapsular a lógica multithreading em classes reutilizáveis que podem ser examinadas e testadas independentemente. O próprio Framework oferece muitas construções de thread de nível superior, abordadas posteriormente.

O thread também incorre em um custo de recurso e CPU na programação e troca de threads (quando há mais threads ativos que núcleos de CPU) - e também há um custo de criação/desmontagem. O multithreading nem sempre acelera seu aplicativo - pode até abrandá-lo se usado em excesso ou de forma inadequada. Por exemplo, quando operação pesada de E/S está envolvida, pode ser mais rápido que alguns threads de trabalho executem tarefas em sequência do que 10 threads sendo executados ao mesmo tempo. 

### Gerenciando um thread

A classe Thread não é algo que você deve usar em seus aplicativos, exceto quando você tiver necessidades especiais. No entanto, ao usar a classe Thread, você tem controle sobre todas as opções de configuração. Você pode, por exemplo, especificar a prioridade do seu Thread, informar ao Windows que seu Thread está demorando ou configurar outras opções avançadas.  A classe System.Threading.Thread contém os seguintes métodos e propriedades comuns, que são úteis para gerenciar um thread.

|     Propriedades          |     Descrição                                                                                   |
|---------------------------|-------------------------------------------------------------------------------------------------|
|     CurrentContext        |     Obtém o contexto   atual no qual o thread está em execução.                                 |
|     CurrentThread         |     Obtém o thread em   execução no momento.                                                    |
|     IsAlive               |     Obtém um valor que   indica o status de execução do thread atual.                           |
|     IsBackground          |     Obtém ou define um   valor que indica se um thread é ou não um thread de segundo plano.     |
|     IsThreadPoolThread    |     Obtém um valor que   indica se um thread pertence ao pool de threads gerenciados ou não.    |
|     ManagedThreadId       |     Obtém um   identificador exclusivo para o thread gerenciado atual.                          |
|     Name                  |     Obtém ou define o   nome do thread.                                                         |
|     Priority              |     Obtém ou define um   valor que indica a prioridade de agendamento de um thread.             |
|     ThreadState           |     Obtém um valor que   contém os estados do thread atual.                                     |

| Métodos | Descrição | 
|:----------|------|
| Abort() | Gera um ThreadAbortException no thread no qual ele é invocado, para iniciar o processo de encerramento do thread. Geralmente, a chamada a esse método termina o thread. | 
| Interrupt()  |  Interrompe um thread que está no estado de thread WaitSleepJoin. |
| Join()  |  Bloqueia o thread de chamada até que o thread representado por essa instância termine, enquanto continua a executar COM padrão e o bombeamento de SendMessage. | 
| Join(Int32) | Bloqueia o thread de chamada até que o thread representado por essa instância termine ou até que o tempo especificado tenha decorrido, enquanto continua executando o COM padrão e o bombeamento de SendMessage. | 
| Join(TimeSpan)  |  Bloqueia o thread de chamada até que o thread representado por essa instância termine ou até que o tempo especificado tenha decorrido, enquanto continua executando o COM padrão e o bombeamento de SendMessage. |
| Resume()  |  Retoma um thread que foi suspenso. | 
| Sleep(Int32) | Suspende o thread atual no número especificado de milissegundos. | 
| Sleep(TimeSpan)  |  Suspende o thread atual para o período de tempo especificado.  |
| Start()  | Faz com que o sistema operacional altere o estado da instância atual para Running. | 
| Start(Object) | Faz com que o sistema operacional altere o estado da instância atual para Running e, opcionalmente, fornece um objeto que contém dados a serem usados pelo método executado pelo thread. | 
| Suspend()  | Suspende o thread ou, se o thread já está suspenso, não tem efeito. |

### Iniciando um thread

É um processo simples trabalhar com threads:
1.	Crie um objeto thread .
2.	Inicie o thread 
3.	Faça mais trabalho no método de chamada.
4.	Aguarde a thread terminar.
5.	Continue o trabalho no método de chamada.

Você inicia um thread fornecendo um delegado que representa o método que o thread deve executar em seu construtor de classe. Em seguida, você chama o método Start para iniciar a execução.

| Construtores | Descrição | 
|:----------|------|
| Thread(ParameterizedThreadStart) | Inicializa uma nova instância da classe Thread, especificando um delegado que permite que um objeto seja passado para o thread quando o thread for iniciado. | 
| Thread(ParameterizedThreadStart, Int32)  |  Inicializa uma nova instância da classe Thread, especificando um delegado que permite que um objeto seja passado para o thread quando o thread é iniciado e especificando o tamanho máximo da pilha para o thread. |
| Thread(ThreadStart)  | Inicializa uma nova instância da classe Thread. |
| Thread(ThreadStart, Int32)  | Inicializa uma nova instância da classe Thread, especificando o tamanho máximo da pilha do thread. |

Dentro do MainThread, um thread pode ser inicializado usando a classe Thread do namespace System.Threading. Um thread pode iniciar sua execução quando um método Thread.Start() é chamado. Os construtores de Thread podem usar um dos dois tipos delegados, dependendo se você pode passar um argumento para o método a ser executado.

### ThreadStart

Se o método não tiver argumentos, você passará um ThreadStart é um delegado para o construtor, representa o método que é executado em um thread. Ele tem a assinatura: 
public delegate void ThreadStart()

O método Start retorna imediatamente, muitas vezes antes do novo thread realmente começar. Você pode usar as propriedades ThreadState e IsAlive para determinar o estado do thread a qualquer momento, mas essas propriedades nunca devem ser usadas para sincronizar as atividades dos threads.
- Referenciando "MyThreadMethod " usando explicitamente delegate "ThreadStart" sem parâmetros
```csharp
Thread variableName = new Thread (novo ThreadStart (MyThreadMethod));
```

- Também podemos referenciar "MyThreadMethod " para encadear sem usar explicitamente o delegate "ThreadStart".
```csharp
Thread variableName = new Thread (MyThreadMethod);
```

```csharp
static void MyThreadMethod()
{
    Console.WriteLine("Hello From My Custom Thread");
    for (int i = 0; i < 10; i++)
    {
        Console.Write(" {0} ", i);
    }
    Console.WriteLine();
    Console.WriteLine("Bye From My Custom Thread");
}

Thread myThread = new Thread(new ThreadStart(MyThreadMethod));
myThread.Start();

Console.WriteLine("Hello From Main Thread");

```

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/hellofrom.png" alt="Image" width="350px" />
</p>

O Tópico Principal inicializa “mythread” e imprime “Hello From Main Thread”. Enquanto "mythread" estava sendo inicializado, "myThread.Start ()" altera seu estado para execução e depois executa "MyThreadMethod ()". "Hello From Main Thread" fazia parte do MainThread e foi exibido na tela primeiro, porque "myThread" estava demorando para mudar seu estado para execução.
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/mythread.png" alt="Image" width="500px" />
</p>
<p align="center">
  <img src="https://raw.gibusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/hellothread.png" alt="Image" width="400px" />
</p>

### ParameterizedThreadStart

Se o método tiver um argumento, você passará um delegado ParameterizedThreadStart para o construtor. Esta versão do método MyThreadMethod tem um único parâmetro object. Ele tem a assinatura: 

```csharp
public delegate void ParameterizedThreadStart(object obj)
```

- Exemplo de "MyThreadMethod " usando impicitamente o delegate "ThreadStart" com parâmetros:

```csharp
static void MyThreadMethod_Param(Object param)
{
    Console.WriteLine("Hello From My Custom Thread");
    for (int i = 0; i < (int)param; i++)
    {
        Console.Write("{0}", i);
    }
    Console.WriteLine();
    Console.WriteLine("Bye From My Custom Thread");
}

Thread myThread = new Thread(MyThreadMethod_Param);
myThread.Start(20);
//OU
Thread myThread_param = new Thread(new ParameterizedThreadStart(MyThreadMethod_Param));
myThread_param.Start(50);

```
### Start(Object)

O Start(Object) faz com que o sistema operacional altere o estado da instância atual para Running e, opcionalmente, fornece um objeto que contém dados a serem usados pelo método executado pelo thread. Quando um thread está no estado de ThreadState.Running, o sistema operacional pode agendá-lo para execução.

```csharp
public class Work
{
    public static void StaticMethod(object data)
    {
        Console.WriteLine("StaticMethod is running on another thread. Data='{0}'", data);

        // Pause for a moment to provide a delay to make threads more apparent.
        Thread.Sleep(5000);
        Console.WriteLine("StaticMethod called by the worker thread has ended.");
    }

    public void InstanceMethod(object data)
    {
        Console.WriteLine("InstanceMethod is running on another thread. Data='{0}'", data);

        // Pause for a moment to provide a delay to make threads more apparent.
        Thread.Sleep(3000);
        Console.WriteLine("InstanceMethod called by the worker thread has ended.");
    }
}

// Start a thread that calls a parameterized static method.
Thread newThread = new Thread(Work.StaticMethod);
newThread.Start(42);

Work owork = new Work();
// Start a thread that calls a parameterized instance method.
newThread = new Thread(owork.InstanceMethod);
newThread.Start("The answer.");
```

### Thread.Join()

O método Thread.Join() é usado para manter o thread de chamada em espera até que o thread chamado não seja parado ou sua execução seja encerrada (Similiar ao que ocorre ao métodos delegado e a instrução Task.Wait()). Thread.Join() altera o estado do thread de chamada para ThreadState.WaitSleepJoin. Além disso, o Thread.Join() não pode ser chamado em um thread que não esteja no estado ThreadState.Unstarted.

```csharp
//Instantiate a thread
Thread myThread = new Thread(new ThreadStart(MyThreadMethod));
//Start the execution of thread
myThread.Start();
//Wait until mythread is terminated
myThread.Join();

//Everything else is part of Main Thread.
Console.WriteLine("Hello From Main Thread");
```

Desta vez, devido ao método “mythread.Join()”, MainThread (thread de chamada) imprimirá “Hello From Main Thread” por último, porque o método “mythread.join ()” força MainThread (thread de chamada) a esperar até que mythread seja não encerrado.
  
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/mythreadjoin.png" alt="Image" width="500px" />
</p>

### Thread.Sleep

O Thread.Sleep(5000) é usado para suspender a execução de um thread atual por um número especificado de milissegundos, 5000 milissegundos corresponde a 5 segundos. Thread.Sleep (0) é usado para sinalizar ao Windows que esse thread foi concluído. Em vez de esperar que todo o intervalo de tempo do thread termine, ele mudará imediatamente para outro thread.

O exemplo a seguir usa a sobrecarga do método Sleep(TimeSpan) para bloquear o thread principal do aplicativo cinco vezes, por dois segundos a cada vez.
```csharp
TimeSpan ts = new TimeSpan(0, 0, 2);

for (int i = 1; i <= 5; i++)
{
    Console.WriteLine("Thread paused for {0} second", 2);

    // Pause thread for 1 second
    Thread.Sleep(ts);

    Console.WriteLine("i value: {0}", i);
}

```

### Multi-Threading

Para melhorar a capacidade de resposta do seu aplicativo, foi introduzida a noção de multithreading. Multi-threading é a extensão da multitarefa. Multi-threading é a capacidade de um sistema operacional para subdividir a operação específica dentro de um único aplicativo em threads individuais. Multi-threading aumenta a capacidade de resposta do sistema, pois, se um thread do aplicativo não estiver respondendo, um thread gera outro thread para fazer a busca e a espera enquanto o thread pai continuava executando outro trabalho. Quando os dados eram necessários, o thread pai era bloqueado, aguardando que o thread gerado terminasse seu trabalho e o usuário não precisaria ficar inativo. Esse padrão é conhecido como padrão fork-join.

Em C#, o namespace System.Threading é usado para criar e gerenciar threads em um aplicativo multithread. O multithreading é diferente da multitarefa no sentido de que a multitarefa permite várias tarefas ao mesmo tempo, enquanto o multithread permite que vários threads de uma única tarefa (programa, processo) sejam processados pela CPU ao mesmo tempo. Ou seja, o sistema operacional divide o tempo de processamento não apenas entre aplicativos diferentes, mas também entre cada thread dentro de um aplicativo.


| Comparação | Multitarefa | Multithreading |
|:----------|------|---------------------|
| Basic | Permite que a CPU execute várias tarefas ao mesmo tempo. |  Permite que a CPU execute vários threads de um processo simultaneamente. |
| Comutação  | A CPU alterna entre programas com freqüência. | A CPU alterna entre os threads com freqüência. |
| Memória e Recurso  |  O sistema tem que alocar memória e recursos separados para cada programa que a CPU está executando. |  O sistema tem que alocar memória para um processo, vários threads desse processo compartilha a mesma memória e recursos alocados para o processo |


A seguir, estão algumas das desvantagens dos aplicativos multithread:
- Todos os threads consomem muitos recursos. Eles precisam de muita memória (1 MB é padrão) e sempre que o agendador alternar entre os threads, o processador estará ocupado salvando o contexto do thread de suspensão e restaurando o contexto do thread em execução.
- Se seu aplicativo criar muitos threads, a alternância de contexto consumirá uma quantidade considerável de tempo.
- Como o thread precisa de muita memória, geralmente leva uma quantidade considerável de tempo para o sistema criar uma banda de rodagem e também leva algum tempo para destruí-la.

Quando um processo é iniciado, o Common Language Runtime cria automaticamente um única thread de primeiro plano para executar o código do aplicativo. Junto com esse thread de primeiro plano principal, um processo pode criar um ou mais threads para executar uma parte do código do programa associado ao processo. Esses threads podem ser executados em primeiro plano ou em segundo plano. Além disso, você pode usar a classe ThreadPool para executar código em threads de trabalho que são gerenciados pelo Common Language Runtime.
- A thread única, também chamado de thread 'principal', é criado automaticamente pelo sistema operacional. 
- Uma thread é um caminho de execução e é executada no ambiente isolado do processo. Ou seja, é executada dentro de um processo separado do sistema operacional e opera independentemente de outros caminhos de execução
- Outra thread pode ser criada e iniciada:
o	Usando a classe Thread
o	Chamando o método Start 


```csharp
static void RunSequencial()
{
    double result = 0d;

    // Call the function to read data from I/O 
    result += ReadDataFromIO();

    // Add the result of the second calculation 
    result += DoIntensiveCalculations();

    // Print the result 
    Console.WriteLine("The result is {0}", result);
}

static void RunWithThreads()
{
    double result = 0d;

    // Create the thread to read from I/O 
    var thread = new Thread(() => result = ReadDataFromIO());

    // Start the thread 
    thread.Start();

    // Save the result of the calculation into another variable 
    double result2 = DoIntensiveCalculations();

    // Wait for the thread to finish 
    thread.Join();

    // Calculate the end result 
    result += result2;

    // Print the result 
    Console.WriteLine("The result is {0}", result);
}

static double ReadDataFromIO()
{
    // We are simulating an I/O by putting the current thread to sleep. 
    Thread.Sleep(5000);
    return 10d;
}

static double DoIntensiveCalculations()
{
    // We are simulating intensive calculations 
    // by doing nonsens divisions 
    double result = 100000000d;
    var maxValue = Int32.MaxValue;
    for (int i = 1; i < maxValue; i++)
    {
        result /= i;
    }

    return result + 10d;
}

// We are using Stopwatch to time the code 
Stopwatch sw = Stopwatch.StartNew();
// Here we call different methods 
// for different ways of running our application. 
RunSequencial();
RunWithThreads();

// Print the time it took to run the application. 
Console.WriteLine("We're done in {0}ms!", sw.ElapsedMilliseconds);

if (Debugger.IsAttached)
{
    Console.Write("Press any key to continue . . .");
    Console.ReadKey(true);
}
```

### ThreadPriority

A prioridade da thread define quanto tempo de CPU um thread terá para execução. Quando um thread  é criado, inicialmente ele é atribuído com prioridade Normal. Tanto o seu processo como o seu thread têm uma prioridade. A atribuição de baixa prioridade é útil para aplicativos como um protetor de tela. Esse aplicativo não deve competir com outros aplicativos pelo tempo de CPU. Um thread de prioridade mais alta deve ser usado apenas quando for absolutamente necessário. Um thread pode ser atribuído com qualquer uma das seguintes prioridades:

| Prioridade | Explicação | 
|:----------|------|
| High | O thread agendará antes dos threads com qualquer prioridade | 
| AboveNormal  |  O thread será agendado antes dos threads com prioridade normal |
| Normal  |  Será agendado antes dos Threads com prioridade BelowNormal | 
| BelowNormal  |  O thread será agendado antes dos threads com prioridade mais baixa |
| Lowest  |  Agendará após Threads com prioridade BelowNormal | 

```csharp
private static void myMethod()
{
    //Get Name of Current Thread
    string threadName = Thread.CurrentThread.Name.ToString();
    //Get Priority of Current Thread
    string threadPriority = Thread.CurrentThread.Priority.ToString();
    uint count = 0;
    while (stop != true) { count++; }

    Console.WriteLine("{0,-11} with {1,11} priority has a count = {2,13}",
        Thread.CurrentThread.Name, Thread.CurrentThread.Priority.ToString(), count);
}

Thread thread1 = new Thread(new ThreadStart(myMethod));
thread1.Name = "Thread 1";
thread1.Priority = ThreadPriority.Lowest;

Thread thread2 = new Thread(new ThreadStart(myMethod));
thread2.Name = "Thread 2";
thread2.Priority = ThreadPriority.Highest;

Thread thread3 = new Thread(new ThreadStart(myMethod));
thread3.Name = "Thread 3";
thread3.Priority = ThreadPriority.BelowNormal;

thread1.Start();
thread2.Start();
thread3.Start();
Thread.Sleep(10000);
stop = true;

```

O exemplo acima mostra que o tempo de CPU de um thread depende de sua prioridade. No exemplo, o Thread 2 tem uma prioridade acima dos outros, portanto, incrementa mais o valor da contagem usando mais tempo de CPU. Embora o Thread 3 tenha a menor prioridade, portanto, o número de incrementos é menor que os outros threads.

### ThreadStatic

ThreadStatic é um atributo usado no topo de um campo estático para tornar seu valor exclusivo (local) para cada thread.

```csharp
[ThreadStatic]
static int _count_ts = 0;
static int _count = 0;

static void Main(string[] args)
{
    Thread threadA = new Thread(() =>
    {
        for (int i = 0; i < 10; i++)
        {
            Console.WriteLine("ThreadA _count_ts = {0} ", _count_ts++);
            Console.WriteLine("   ThreadA _count = {0} ", _count++);
        }
    });
    Thread threadB = new Thread(() =>
    {
        for (int i = 0; i < 10; i++)
        {
            Console.WriteLine("ThreadB _count_ts = {0} ", _count_ts++);
            Console.WriteLine("   ThreadB _count = {0} ", _count++);
        }
    });
    threadA.Start();
    threadB.Start();

    Console.ReadKey();
} 
```
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/threadstatic.png" alt="Image" width="100%" />
</p>

No snippet de código acima, o threadA e o threadB têm seus valores locais exclusivos com o atributo "ThreadStatic" _count_ts. Ambos os threads aumentaram o valor de _count 10 vezes. O resultado final não é 19, porque cada thread aumentou o valor de sua cópia local da variável _count_ts. Na variável _count não marcou com o atributo "ThreadStatic", portanto, os dois threads compartilharam a mesma variável _count. Quando um thread incrementa o valor de _count, ele afeta o valor da _count que é usada no outro thread chegando o valor até 19.
 
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/threadb.png" alt="Image" width="350px" />
</p>

### Classe ThreadLocal<T>

Se você deseja usar dados locais em um thread e inicializá-lo para cada thread, pode usar a classe ThreadLocal <T>. Essa classe leva um delegado para um método que inicializa o valor. O código abaixo mostra um exemplo.

```csharp
public static ThreadLocal<int> _field = new ThreadLocal<int>(() =>
                                {
                                    return Thread.CurrentThread.ManagedThreadId;
                                });

static void Main(string[] args)
{
    new Thread(() =>
    {
        for (int x = 0; x < _field.Value; x++)
        {
            Console.WriteLine("Thread A: {0}", x);
        }
    }).Start();
    new Thread(() =>
    {
        for (int x = 0; x < _field.Value; x++)
        {
            Console.WriteLine("Thread B: {0}", x);
        }
    }).Start();

    Console.ReadKey();
}
```


Aqui você vê outro recurso do .NET Framework. Você pode usar a classe Thread.CurrentThread para solicitar informações sobre o thread que está sendo executado. Isso é chamado de contexto de execução do thread. Essa propriedade fornece acesso a propriedades como a cultura atual do thread (um CultureInfo associado ao thread atual usado para formatar datas, horas, números, valores de moeda, a ordem de classificação do texto, convenções de maiúsculas e minúsculas) e principal ( representando o contexto de segurança atual), prioridade (um valor para indicar como o thread deve ser agendado pelo sistema operacional) e outras informações.

Quando um thread é criado, o tempo de execução garante que o contexto de execução do thread inicial flua para o novo thread. Dessa forma, o novo thread tem os mesmos privilégios que o thread pai.

Essa cópia de dados custa alguns recursos, no entanto. Se você não precisar desses dados, poderá desativar esse comportamento usando o método ExecutionContext.SuppressFlow.

### Threads em primeiro e segundo plano

Threads em segundo plano são idênticos aos threads em primeiro plano com uma exceção: um thread em segundo plano não mantém um processo em execução se todos os threads de primeiro plano tiverem terminado. Depois que todos os threads de primeiro plano forem interrompidos, o tempo de execução interromperá todos os threads em segundo plano e será desligado. As instâncias da classe Thread representam threads em: 
- **Primeiro plano (Foreground)**
o	O thread do aplicativo principal.
o	Todos os threads criados chamando um construtor de classe Thread.
o	Mantem o aplicativo ativo enquanto estiver em execução
o	Quando concluído, o aplicativo termina e todos os threads em segundo plano são encerrados imediatamente
o	Por padrão, threads criados explicitamente são threads em primeiro plano
- **Segundo plano (Background)**
o	Threads do pool de threads mantidos pelo tempo de execução. Você pode configurar o pool de threads e agendar o trabalho em threads do pool de threads usando a classe ThreadPool.
o	As operações assíncronas que usam as classes Task e Task<TResult> baseadas em tarefas são executadas automaticamente em threads do pool de threads. 
o	Todos os threads que entram no ambiente de execução gerenciado por meio de código não gerenciado.
o	Excelente para tarefas como serviços de pesquisa ou informações de registro

Os threads em segundo plano são úteis para qualquer operação que deve continuar desde que um aplicativo esteja em execução, mas não deve impedir que o aplicativo seja encerrado, como monitoramento de alterações do sistema de arquivos ou conexões de soquete de entrada.

Você pode alterar um thread para ser executado em segundo plano definindo a propriedade IsBackground a qualquer momento. Por padrão, o valor de Thread.IsBackground é falso, que o torna um thread em primeiro plano. 
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/isbackground.png" alt="Image" width="100%" />
</p>

 

Se você executar o código a seguir com a propriedade IsBackground definida como true, o aplicativo será encerrado imediatamente. Se você defini-lo como false (criando um thread em primeiro plano), o aplicativo imprimirá a mensagem ThreadProc dez vezes.

```csharp
static void MyThreadMethod()
{
    Console.WriteLine("Start of MyThread");
    for (int i = 0; i < 10; i++)
    {
        //suspend the thread for 100 milliseconds
        Thread.Sleep(100);
        Console.Write("{0} ", i);
    }

    Console.WriteLine();
    Console.WriteLine("End of MyThread");
    Console.ReadKey();
}

//Instantiate a thread
Thread myThread = new Thread(new ThreadStart(MyThreadMethod));
//by default Isbackgrount value is always false
myThread.IsBackground = false;
//Start the execution of thread
myThread.Start();
//Everything else is part of Main Thread.
Console.WriteLine("Hello From Main Thread");
```
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/threadstart.png" alt="Image" width="350px" />
</p>


O exemplo a seguir ilustra a diferença entre os threads de primeiro plano e de segundo plano sem utilizar a propriedade IsBackground. O método Task.Run é novo no .NET Framework 4.5, ele inicia uma tarefa que é executada em um thread em segundo plano a partir do ThreadPool. Como mostra a saída, o loop é interrompido antes de ser executado por cinco segundos.  O Thread.Sleep(500) é usado para suspender a execução de um thread atual por um número especificado de milissegundos.

```csharp

static void Count()
{
    // Set this condition number higher than 8 (which is the condition in Task.Run)
    // to see that this foreground thread continues to run when the Task completes
    // Set this condition number lower than 8 to see that when this foreground thread
    // completes the background task thread ends.
    for (int i = 0; i < 4; i++)
    {
        System.Threading.Thread.Sleep(500);
        Console.Write("FG ");
    }
}

// Starts a new foreground thread running the Count method
// writes "FG" in the output
Thread t = new Thread(Count);
t.Start();

// Starts a background thread that writes "BG" in the output
Task task = Task.Run(() =>
{
    // The task is running on a background thread and will
    // produce 8 BG's in the output
    for (int i = 0; i < 8; i++)
    {
        Thread.Sleep(500);
        Console.Write("BG ");
    }
});
```
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/ellapsed.png" alt="Image" width="400px" />
</p>

### Classe BackgroundWorker 

O .NET 2.0 introduziu uma classe chamada System.ComponentModel.BackgroundWorker que abstrai a criação do thread e o uso do pool de threads. A implementação da classe BackgroundWork garante que, em um aplicativo Windows Forms ou WPF, o manipulador de eventos RunWorkerCompleted seja executado por um thread da interface do usuário se RunWorkerAsync for chamado pelo thread da interface do usuário. Em outras palavras, se você iniciar o trabalho em segundo plano dentro de um manipulador de eventos, o evento de conclusão será executado no thread da interface do usuário. 

As tabelas a seguir mostram alguns dos métodos, propriedades e eventos que essa classe oferece.

| Propriedade | Descrição | 
|:----------|------|
| CancellationPending | Defina como true se CancelAsync foi chamado para esta operação em segundo plano. | 
| IsBusy  |  Retorna true depois que o RunAsync foi chamado e antes da operação em segundo plano ser concluída. |
| WorkerReportsProgress  |  Defina essa propriedade como true se desejar que sua operação em segundo plano relate atualizações de progresso. | 
| WorkerSupportsCancellation  |  Defina essa propriedade como true se desejar que sua operação em segundo plano suporte o cancelamento. | 

| Método | Descrição | 
|:----------|------|
| RunWorkerAsync | Registra uma solicitação de início para a operação em segundo plano | 
| ReportProgress  | Gera o evento ProgressChanged |
| CancelAsync  |  Registra uma solicitação de cancelamento para a operação em segundo plano. | 

| Evento | Descrição | 
|:----------|------|
| DoWork | Dispara quando RunWorkerAsync é chamado. É aqui que você chama seu método de execução longa. | 
| ProgressChanged  |  Dispara quando ReportProgress é chamado.  |
| RunWorkerCompleted  | Dispara quando a operação em segundo plano é concluída. Isso pode ser feito porque a operação foi concluída com êxito, como resposta a uma solicitação de cancelamento ou devido a uma exceção não tratada | 		

O fluxo de trabalho do uso da classe BackgroundWorker é o seguinte:
1.	Crie um método que segue a assinatura DoWorkEventHandler.
2.	Nesse método, chame a operação de execução longa. Quando a operação terminar, atribua o resultado da operação à propriedade Result do parâmetro DoWorkEventArgs.
3.	Crie uma instância do BackgroundWorker.
4.	Use o método que você criou na primeira etapa para se inscrever no evento DoWork.
5.	Crie um método que segue a assinatura RunWorkerCompletedEventHandler.
6.	Nesse método, obtenha o resultado da operação de longa execução e atualize a interface do usuário.
7.	Use este método para assinar o evento RunWorkerCompleted, para que seu código saiba quando a operação de longa duração for concluída. Antes de ler o resultado, verifique se a operação de longa execução não gerou uma exceção verificando a propriedade Error do parâmetro RunWorkerCompletedEventArgs. Se a propriedade for nula, significa que nenhuma exceção foi lançada.
8.	Opcionalmente, crie um método a ser usado para relatar o progresso, seguindo a assinatura ProgressChangedEventHandler e inscrevendo esse método no evento ProgressChanged.
9.	Chame o método RunWorkerAsync para iniciar o trabalho em segundo plano.
10.	Se o trabalho oferecer suporte ao cancelamento e você quiser cancelar o trabalho, poderá chamar o método CancelAsync.

Suponha que você tenha um aplicativo Windows Forms que tenha um formulário com um rótulo chamado lblResult e um botão chamado btnRun. Se você usar o método de longa duração da seção anterior juntamente com BackgroundWork, o código resultante pode ter esta aparência

```csharp
private void btnRun_Click(object sender, EventArgs e)
{
    _worker = new BackgroundWorker();
    _worker.DoWork += _worker_DoWork;
    _worker.RunWorkerCompleted += _worker_RunWorkerCompleted;

    if (!_worker.IsBusy)
    {
        _worker.RunWorkerAsync();

        //ERRO de race conditions
        //new Thread(() => _worker.RunWorkerAsync()) { Name = "RunWorkThread" }.Start();
    }
}

//ERRO de race conditions
//void _worker_RunWorkerCompleted(object sender, RunWorkerCompletedEventArgs e)
//{
//    lblResult.Text = e.Result.ToString();
//}

void _worker_RunWorkerCompleted(object sender, RunWorkerCompletedEventArgs e)
{
    if (this.InvokeRequired)
        this.Invoke(new Action<string>(UpdateLabel), e.Result.ToString());
    else
        UpdateLabel(e.Result.ToString());
}

private void UpdateLabel(string text)
{
    lblResult.Text = text;
}

void _worker_DoWork(object sender, DoWorkEventArgs e)
{
    // Ocorre erro pois está tentando atribuir o valor de lblResult.Text
    // Que esta no thread da interface (primeiro plano) que chamou o BackgroundWorker
    // para realizar a tarefa que está em outro thread em segundo plano
    //lblResult.Text = DoIntensiveCalculations().ToString();
    e.Result = DoIntensiveCalculations();
}

static double DoIntensiveCalculations()
{
    // We are simulating intensive calculations 
    // by doing nonsens divisions 
    double result = 100000000d;
    var maxValue = Int32.MaxValue;
    for (int i = 1; i < maxValue; i++)
    {
        result /= i;
    }
    return result + 10d;
} 
```

**Observe que**:
1.	Você moveu o código da interface do usuário para seu próprio método. Nesse caso, você chamou o método UpdateLabel.
2.	No método worker_RunWorkerCompleted, você verifica a propriedade InvokeRequired. Essa propriedade é definida na classe Control e, como tal, está presente em todos os controles em uma página. InvokeRequired é definido como false se você o chamar do thread da interface do usuário e true, caso contrário.
3.	Se você estiver no thread da interface do usuário, basta chamar o UpdateLabel. Se você estiver em outro thread, deverá chamar o método Invoke, que é definido na classe Control.
4.	O método Invoke toma como o primeiro parâmetro um delegado, significando que qualquer método pode ser colocado lá. A nova chamada do construtor Action<string> () é usada para garantir que você obtenha um delegado. Se o seu método tiver uma assinatura diferente, você deverá alterar esse construtor adequadamente. O restante dos parâmetros do método Invoke são enviados diretamente para o método que você deseja executar. Invoke coloca a chamada do método em uma fila para ser atendida pelo thread da interface do usuário.

### Race Conditions 

Um dos maiores problemas mencionados anteriormente foi que seu aplicativo pode não responder, dando ao usuário a impressão de que o aplicativo está desligado. O motivo disso geralmente ocorre porque um trabalho pesado é colocado no thread responsável pela atualização da interface do usuário. Para melhorar o desempenho percebido do aplicativo, você pode mover esse trabalho pesado para outro thread. 

Os aplicativos Windows Forms e WPF têm threads dedicados que atualizam a interface do usuário para evitar uma situação que possa surgir em aplicativos multithread, chamados condições de corrida (race conditions). Uma condição de corrida ocorre quando dois ou mais threads acessam dados compartilhados, para gravação, ao mesmo tempo. Se você tentar atualizar a interface do usuário (thread em primeiro plano) de outro thread (que realiza o serviço, em segundo plano), o .NET Framework emitirá uma InvalidOperationException contendo a seguinte mensagem:
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/lblresult.png" alt="Image" width="400px" />
</p>

Se o BackgroundWorker for iniciado a partir de outra thread a partir da interface do usuário, você obteria a mesma exceção mencionada anteriormente. 
 <p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/lblresulterror.png" alt="Image" width="100%" />
</p>

Como nos aplicativos Windows Forms, os aplicativos WPF têm um thread de interface do usuário dedicado. Diferentemente do Windows Forms, o WPF possui um thread extra responsável pela renderização da interface do usuário. Esse segundo thread é privado para o WPF e você não tem acesso a ele no seu aplicativo. O código para o aplicativo WPF parece quase o mesmo do aplicativo Windows Forms, a única diferença é como você atualiza o rótulo - em vez de definir a propriedade Text, você define a propriedade Content. Esta solução sofre do mesmo problema que a solução Windows Forms sofreu. Se o BackgroundWorker for acionado a partir de outro thread que não seja o thread da interface do usuário, quando você tentar atualizar a interface do usuário, o .NET Framework emitirá uma InvalidOperationException. A solução para esse problema é semelhante à da seção anterior, mas é muito mais simples. O worker_RunWorkerCompleted deve se parecer com o seguinte:
```csharp
void _worker_RunWorkerCompleted(object sender, RunWorkerCompletedEventArgs e) {

    // lblResult.Content = e.Result;
    // Instead of updating the UI directly we call Dispatcher.Invoke
    this.Dispatcher.Invoke(() => lblResult.Content = e.Result);
}
```

Como você pode ver, basta chamar o método Dispatcher.Invoke em todas as situações. Essa chamada garante que a expressão lambda é executado pelo thread da interface do usuário, independentemente de qual thread o método é chamado. Quando você precisar atualizar a interface do usuário, mantenha o trabalho que não seja da interface do usuário ao mínimo. Você deve despachar apenas o código que atualiza a interface do usuário (no exemplo anterior, apenas o código que atualiza o rótulo). Se no seu código, depois de obter o resultado do BackgroundWorker, você precisar fazer mais processamento antes de atualizar a interface do usuário, faça esse processamento antes de chamar o método Dispatch.Invoke para aplicativos WPF ou o método Invoke para aplicativos Windows Forms.

Se o seu aplicativo for direcionado para o .NET 4.5, o novo modelo de programação async/await cuida disso para você. Se você direcionar uma versão do .NET anterior à 4.5, deverá cuidar disso sozinho.

### THREADPOOL

O ThreadPool é uma coleção de threads recicláveis em segundo plano pré-criados por um sistema e estão disponíveis para executar qualquer tarefa quando necessário. Iniciar um novo thread requer recursos (Normalmente algumas centenas de microssegundos), isso pode se tornar visível se muitos threads estiverem sendo criados para operações curtas. Muitos aplicativos também criam threads que passam muito tempo no estado de repouso, aguardando a ocorrência de um evento. Existem situações também em que threads podem entrar em estado de suspensão apenas para serem despertados periodicamente para sondar informações de status de alteração ou atualização. 

O pool de threads permite que você use threads com mais eficiência em tais situações, fornecendo ao aplicativo um pool de threads de trabalho que são gerenciados pelo sistema. Quando um programa requer um thread extra, é mais eficiente usar os threads livre disponíveis em na coleção de threads do ThreadPool, pois pode economizar o custo de criação de um thread. Quando um thread conclui sua execução, ele pode voltar ao ThreadPool para que outros programas possam reutilizar o mesmo thread novamente. 

Quando o pool de threads reutiliza um thread, ele não limpa os dados no armazenamento local de thread ou em campos que são marcados com o atributo ThreadStaticAttribute ([ThreadStatic] visto anteriormente). Portanto, quando um método examina o armazenamento local do thread ou os campos marcados com o atributo ThreadStatic, os valores que ele encontra podem ser deixados de um uso anterior do thread do pool de threads.

Há um pool de threads por processo. A partir do .NET Framework 4, o tamanho padrão do pool de threads de um processo depende de vários fatores, como o tamanho do espaço de endereço virtual. O pool de threads cria e destrói threads de trabalho a fim de otimizar a taxa de transferência, que é definida como o número de tarefas concluídas por unidade de tempo. Pouquíssimos threads podem não fazer um uso ideal dos recursos disponíveis, enquanto muitos threads podem aumentar a contenção de recursos. Como o ThreadPool limita o número disponível de threads, você obtém um grau menor de paralelismo do que a classe Thread comum. Mas o pool de threads também tem muitas vantagens.

Por exemplo, um servidor Web que atenda solicitações recebidas. Todos esses pedidos chegam em um tempo e frequência desconhecidos. O conjunto de threads garante que cada solicitação seja adicionada à fila e que, quando um thread se torna disponível, é processado. Isso garante que seu servidor não trava com a quantidade de solicitações. Se você estender threads manualmente, poderá facilmente derrubar seu servidor se receber muitas solicitações. Cada solicitação possui características únicas no trabalho que elas precisam fazer. O que o pool de threads faz é mapear esse trabalho nos threads disponíveis no sistema. Obviamente, você ainda pode receber tantas solicitações que fica sem threads. Os pedidos começam a ficar na fila e isso faz com que o servidor da Web não responda.
O pool de threads gerencia automaticamente a quantidade de threads necessária para manter-se por perto. Quando é criado, ele começa vazio. Quando uma solicitação é recebida, ele cria threads adicionais para lidar com essas solicitações. Desde que ela possa concluir uma operação antes que uma nova chegue, nenhum novo thread precisa ser criado. Se novos threads não estiverem mais em uso após algum tempo, o conjunto de threads poderá eliminar esses threads, para que não usem mais nenhum recurso.

A classe System.Threading.ThreadPool oferece vários métodos estáticos que você pode chamar para manipular o número de threads no pool de threads que podem ser usados para executar tarefas, postar os itens de trabalho, processar E/S assíncrona, aguardar em nome de outros threads e processar temporizadores. A tabela abaixo lista alguns dos métodos que poedem ser utilizados.

| Método | Descrição | 
|:----------|------|
| CorSetMaxThreads | Função definida no arquivo mscoree.h. Para alterar o número de threads de código não gerenciado | 
| GetAvailableThreads  |   Recupera a diferença entre o número máximo de threads do pool de threads retornados pelo método GetMaxThreads e o número de ativos no momento. Isso representa o número de threads que podem selecionar itens de trabalho da fila.  | 
| GetMaxThreads | Recupera o número real máximo de threads que podem ser criados pelo pool de threads | 
| GetMinThreads  |  Recupera o número real mínimo de threads que estarão disponíveis no pool de threads |
| QueueUserWorkItem | Adiciona uma solicitação de execução à fila do conjunto de threads. Se houver threads disponíveis no pool de threads, a solicitação será executada imediatamente. | 
| SetMaxThreads  | Define o número máximo de threads que podem ser criados no pool de threads. |
| SetMinThreads  |  Define o número mínimo de threads que estarão disponíveis no conjunto de threads a qualquer momento. | 
| RegisterWaitForSingleObject  | 	Registra um método a ser chamado quando o WaitHandle é especificado quando o primeiro parâmetro é sinalizado ou quando o tempo limite especificado como quarto parâmetro passa. Esse método possui quatro sobrecargas, uma para cada modo, que o tempo limite pode ser expresso como: int, long, unsigned int ou TimeSpan. | 
	
Essa lista não está completa e é recomendado não utilizar nenhum desses métodos. Dessa lista, é mais provável que você use apenas um método: QueueUserWorkItem. O ThreadPool terá um desempenho melhor com seu próprio algoritmo de alocação de threads. Tocar com os limites do conjunto de threads geralmente resulta em desempenho pior, não melhor. Se você acha que seu aplicativo precisa de centenas ou milhares de threads, há algo seriamente errado com a arquitetura do aplicativo e a maneira como ele está usando threads. O método QueueUserWorkItem tem duas sobrecargas:

```csharp
public static bool QueueUserWorkItem (WaitCallback callBack)
public static bool QueueUserWorkItem (WaitCallback callBack, Object state)
```


O parâmetro do tipo System.Threading.WaitCallback, é um delegado definido da seguinte forma:

```csharp
public delegate void WaitCallback(Object state)
```


O pool de threads funciona da seguinte maneira. Quando você precisa que um método de execução longa seja executado em um thread separado, em vez de criar um novo thread, chame o método QueueUserWorkItem para colocar um novo item de trabalho em uma fila gerenciada pelo pool de threads. Não é possível cancelar um item de trabalho após ele ter sido enfileirado. Se houver um thread inativo no pool, ele seleciona o item de trabalho e o executa até a conclusão, como qualquer thread. Se não houver um thread disponível e o número total no pool for menor que MaxThreads, o pool criará um novo thread para executar o item de trabalho; caso contrário, o item de trabalho do trabalho aguardará na fila pelo primeiro thread disponível. SetMinThread é usado para preencher previamente o pool com threads para melhorar o desempenho do seu aplicativo quando você souber que irá usar o pool de threads. A prioridade de um thread em pool pode ser alterada (Thread.CurrentThread.Priority = ThreadPriority.AboveNormal) , e ele será restaurado ao normal quando liberado de volta para o pool

```csharp
static void ThreadProc(Object stateInfo)
{
    // No state object was passed to QueueUserWorkItem, so stateInfo is null.
    Console.WriteLine("Hello from the thread pool.");
}

static double ReadDataFromIO()
{
    // We are simulating an I/O by putting the current thread to sleep. 
    Thread.Sleep(5000);
    return 10d;
}

// Queue the thread.
ThreadPool.QueueUserWorkItem(new WaitCallback(ThreadProc));

Console.WriteLine("Hello From Main Thread.");
// The thread pool uses background threads, its important
// to keep main thread busy otherwise program will terminate
// before the background thread complete its execution
Console.ReadLine(); //Wait for Enter
Console.WriteLine("Hello Again from Main Thread.");
// Queue the thread with Lambda
ThreadPool.QueueUserWorkItem((s) =>
{
    Console.WriteLine("Hi I'm another free thread from thread pool");
});

ThreadPool.QueueUserWorkItem((x) => result += ReadDataFromIO());
// Save the result of the calculation into another variable 
double result2 = 30;
result += result2;

// Print the result 
Console.WriteLine("The result is {0}", result);

Console.ReadLine(); //Wait for Enter
```

**Explicação**
- WaitCallback é um delegado que representa um método de retorno de chamada a ser executado por um thread pool thread. O método que ele representa pega um objeto.
- ThreadPool.QueueUserWorkItem enfileira um thread em segundo plano disponível para execução.
- Console.ReadLine mantém a thread principal em espera até o usuário pressionar “Enter”.

### Limitação do ThreadPool

1.	É difícil saber quando um thread de um pool de threads terminou sua execução.
2.	Não existe um método “Start”, portanto, não podemos saber quando um thread de um pool de threads iniciou sua execução porque está sendo gerenciado pelo sistema.
3.	Não é possível abortar ou interromper um thread do pool de threads. E o bloqueio de threads em pool pode prejudicar o desempenho
4.	Você não pode definir o nome de um thread em pool, tornando a depuração mais difícil
5.	Threads em pool são sempre threads em segundo plano. Ou seja, suas propriedades IsBackground são true. Isso significa que um thread ThreadPool não manterá um aplicativo em execução depois que todos os threads de primeiro plano tiverem saído.
6.	Não é possível utiliar Join em um thread do pool de threads. Para conseguir isso, você deve usar alguns outros mecanismos.
7.	Não é possível gerenciar um thread que retorna um valor.

### Exemplos de operações que usam ThreadPool:

- Quando você cria um objeto Task ou Task<TResult> para executar alguma tarefa de forma assíncrona, por padrão, a tarefa é agendada para ser executada em um thread do pool de threads.
- Temporizadores assíncronos usam o pool de threads. Threads de pool de threads executam retornos de chamada da classe System.Threading.Timer e geram eventos da classe System.Timers.Timer.
- Quando você usa identificadores de espera registrados, um thread do sistema monitora o status dos identificadores de espera. Quando uma operação de espera é concluída, um thread de trabalho do pool de threads executa a função de retorno de chamada correspondente.

### Delegados assíncronos

O ThreadPool.QueueUserWorkItem não fornece um mecanismo fácil para recuperar valores de retorno de um thread após a conclusão da execução. Invocações de delegado assíncronas (delegados assíncronos para breve) resolvem isso, permitindo que qualquer número de argumentos digitados seja transmitido nas duas direções. Além disso, as exceções não tratadas nos delegados assíncronos são reconvertidas no thread original (ou mais precisamente, no thread que chama EndInvoke) e, portanto, não precisam de tratamento explícito.

Veja como você inicia uma tarefa de trabalho por meio de um delegado assíncrono:
1.	Instancie um delegado visando o método que você deseja executar em paralelo (normalmente um dos delegados predefinidos do Func).
2.	Chame BeginInvoke no delegado, salvando seu valor de retorno IAsyncResult.
a.	BeginInvoke retorna imediatamente para o chamador. Você pode executar outras atividades enquanto o thread em pool estiver funcionando.
3.	Quando você precisar dos resultados, chame EndInvoke no delegado, passando o objeto IAsyncResult salvo.

No exemplo a seguir, usamos uma chamada de representante assíncrona para executar simultaneamente com o thread principal, um método simples que retorna o comprimento de uma string:

```csharp
static int Work(string s) { return s.Length; }

Func<string, int> method = Work;
IAsyncResult cookie = method.BeginInvoke("test", null, null);
//
// ... here's where we can do other work in parallel...
//
int result = method.EndInvoke(cookie);
Console.WriteLine("String length is: " + result);
```


EndInvoke faz três coisas
1.	Aguarda o delegado assíncrono concluir a execução, se ainda não o tiver feito. 
2.	Ele recebe o valor de retorno (assim como quaisquer parâmetros ref ou out). 
3.	Lança qualquer exceção de trabalhador não tratado de volta ao thread de chamada.

Se o método que você está chamando com um delegado assíncrono não tiver valor de retorno, você ainda (tecnicamente) é obrigado a chamar o EndInvoke. Se você optar por não chamar para o EndInvoke, no entanto, precisará considerar o tratamento de exceções no método worker para evitar falhas silenciosas.

Você também pode especificar um delegado de retorno de chamada ao chamar BeginInvoke - um método que aceita um objeto IAsyncResult que é chamado automaticamente após a conclusão. Isso permite que o thread instigador "esqueça" o delegado assíncrono, mas requer um pouco de trabalho extra no final do retorno de chamada:

```csharp
static int Work(string s) { return s.Length; }

static void Done(IAsyncResult cookie)
{
    var target = (Func<string, int>)cookie.AsyncState;
    int result = target.EndInvoke(cookie);
    Console.WriteLine("String length is: " + result);
}

Func<string, int> method = Work;
method.BeginInvoke("test", Done, method);
```


O argumento final para BeginInvoke é um objeto de estado do usuário que preenche a propriedade AsyncState de IAsyncResult. Pode conter qualquer coisa que você quiser; nesse caso, estamos usando-o para passar o delegado do método para o retorno de chamada de conclusão, para que possamos chamar EndInvoke nele.

### Thread.Abort

Para parar um thread, você pode usar o método Thread.Abort. Esse método gera um ThreadAbortException no thread no qual ele é invocado, para iniciar o processo de encerramento do thread. Geralmente, a chamada a esse método termina o thread. No entanto, como esse método é executado por outro thread, pode acontecer a qualquer momento. Quando isso acontece, um ThreadAbortException é lançado no thread de destino. Isso pode deixar um estado corrompido e tornar seu aplicativo inutilizável. Por exemplo, chamar Thread.Abort pode impedir que construtores estáticos executem ou impeçam o lançamento de recursos não gerenciados.

Para encerrar a execução do thread, você geralmente usa o modelo de cancelamento cooperativo. Às vezes, não é possível parar um thread de cooperativa, pois ele executa código de terceiros não projetado para cancelamento cooperativo. O Thread.Abort método no .NET Framework pode ser usado para encerrar forçosamente um thread gerenciado. Quando você chama Abort, o Common Language Runtime gera um ThreadAbortException no thread de destino, que pode ser detectado pelo thread de destino. 

```csharp

static void TestMethod()
{
    try
    {
        while (true)
        {
            Console.WriteLine("New thread running.");
            Thread.Sleep(1000);
        }
    }
    catch (ThreadAbortException abortException)
    {
        Console.WriteLine((string)abortException.ExceptionState);
    }
}

Thread newThread = new Thread(new ThreadStart(TestMethod));
newThread.Start();
Thread.Sleep(1000);

// Abort newThread.
Console.WriteLine("Main aborting new thread.");
newThread.Abort("Information from Main.");

// Wait for the thread to terminate.
newThread.Join();
Console.WriteLine("New thread terminated - Main exiting.");
```


Após a anulação de um thread, ele não poderá ser reiniciado. Se Abort for chamado em um thread que não foi iniciado, o thread será anulado quando Start for chamado. Se Abort for chamado em um thread bloqueado ou estiver em suspensão, o thread será interrompido e anulado. Se Abort for chamado em um thread que foi suspenso, um ThreadStateException será gerado no thread que chamou Aborte AbortRequested será adicionado à propriedade ThreadState do thread que está sendo anulado. Uma ThreadAbortException não é lançada no thread suspenso até que Resume seja chamado. Se Abort for chamado em um thread gerenciado enquanto estiver executando código não gerenciado, um ThreadAbortException não será lançado até que o thread retorne para o código gerenciado.

O método Abort não causa a anulação imediata do thread, porque o thread de destino pode capturar o ThreadAbortException e executar valores arbitrários de código em um bloco finally. Você poderá chamar Thread.Join se precisar esperar até que o thread seja encerrado. Thread.Join é uma chamada de bloqueio que não retorna até que o thread realmente tenha parado de executar ou um intervalo de tempo limite opcional tenha transcorrido. O thread anulado poderia chamar o método ResetAbort ou executar o processamento não associado em um bloqueio finally, então se você não especificar um tempo limite, não será garantido o término da espera.

O Thread.Abort método não tem suporte no .NET Core. Se você precisar encerrar a execução de código de terceiros de modo forçado no .NET Core, execute-o no processo e uso separados Process.Kill . Uma maneira melhor de interromper um thread é usando uma variável compartilhada para que seu destino e seu thread de chamada possam acessar. O código abaixo mostra um exemplo.

```csharp
private static bool stopped = false;

static void Main(string[] args)
{
    Thread newThread = new Thread(new ThreadStart(TestMethod));
    newThread.Start();
    Thread.Sleep(1000);

    //t.Start();
    Console.WriteLine("Press any key to exit");
    Console.ReadKey();
    stopped = true;
    newThread.Join();
}

static void TestMethod()
{
    try
    {
        while (!stopped)
        {
            Console.WriteLine("New thread running.");
            Thread.Sleep(1000);
        }
    }
    catch (ThreadAbortException abortException)
    {
        Console.WriteLine((string)abortException.ExceptionState);
    }
}
```

### TRABALHANDO COM TAREFAS

Na maioria das vezes, você precisa executar algum trabalho de forma unitária e recuperar o resultado sem precisar se preocupar com a implementação subjacente no sistema operacional. Com o .NET 4, a Microsoft apresentou uma nova biblioteca, a TPL (Task Parallel Library), que é uma coleção de classes projetadas para abstrair os threads. Task é uma parte importante da Task Parallel Library, essa unidade de trabalho representa uma operação assíncrona e pode ser executada independentemente. 

| Comparação | Threads | Tasks |
|:----------|------|---------------------|
| Namespace | System.Threading |  System.Threading.Tasks |
| Definição  | 1.	É uma forma de um processo dividir a si mesmo em duas ou mais tarefas que podem ser executadas concorrentemente. <br>  2.	É algo mais próximo do concreto. É um dos muitos possíveis trabalhadores que executa essa tarefa.	 | 1.	Representa uma unidade de trabalho que deverá ser realizada, é uma promessa, ou seja, uma ```Task<T>``` promete devolver um T em algum momento mais tarde. <br> 2.	É algo mais abstrato. É algo que você deseja fazer, está se dizendo que precisa de algo pronto em algum momento futuro.  |
|Exemplo  | Thread.Sleep() consome processamento para esperar um tempo |  Task.Delay() cria uma interrupção no processador (através do OS) para o código ser invocado. |
| Retorno  |  Não há mecanismo direto para retornar o resultado. |  Pode retornar um resultado |
| Exceção  |  Se ocorrer uma exceção não é possível capturá-la na função Pai. |  Uma Task filha pode propagar para a Task pai. |
| Cancelamento  |  Não é possível cancelar um vez enfileirada na ThreadPool. |  Suporta o cancelamento de tarefas através do uso de tokens de cancelamento |
| Operação assíncrona  |  São usadas para concluir operação assíncrona, quebrando o trabalho em pedaços e atribuindo-os as threads separados em segundo plano. |  Representa uma operação assíncrona. Podemos usar as palavras chaves 'async' e 'await' para implementar facilmente operações assíncronas em uma Task ou Tasks encadeadas(pai/filho). |
| Custo   |  Uma thread quase sempre não é desejável, pois tem um alto custo, assim é mais fácil reutilizar uma thread existente do ThreadPool. |  Nem todas as Tasks precisam de uma nova Thread.  Se o sistema tiver várias Tasks, então ele faz uso do ThreadPool e, portanto, não tem a sobrecarga associada à criação de uma thread dedicada usando uma Thread. Reduz o tempo de comutação entre vários threads. |
| Thread  | Ao iniciar um thread, esse thread compete com outros threads da CPU para executar. Às vezes, um thread é interrompido no meio de uma operação e deve aguardar sua vez de executar novamente para poder concluir essa operação. O thread interrompe todas as threads de segundo plano quando a de primeiro plano termina. | Oferece melhor controle programático para executar e aguardar uma tarefa. Permite encadear várias tarefas (relacionamento pai/filho) e pode executar cada tarefa uma após a outra usando ContinueWith().Task aguarda que todos os objetos de tarefas fornecidos concluam a execução. |		
		
```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

Console.WriteLine("Iniciando uma Thread com delay de 5 s");
//Threads
Thread th = new Thread(() =>
{
    Thread.Sleep(5000);
});
Console.WriteLine("Iniciando uma Task com delay de 5 s");
//Tasks
Task t = Task.Factory.StartNew(() =>
{
    Thread.Sleep(5000);
}); 
```

Ao executar o código você vai notar que na execução da Thread vai esperar pelos 5 segundos até terminar. Já a execução da Task ocorre instantâneamente sem o delay de 5 segundos. O que acontece é que no caso da Task é criada uma thread em background para a qual a thread principal não vai aguardar a execução para concluir.

### Task

Uma tarefa representa uma unidade de trabalho que deverá ser realizada. Esta unidade de trabalho pode rodar em uma thread separada e é também possível iniciar uma task de forma sincronizada a qual resulta em uma espera pela thread chamada. Com tarefas, você tem uma camada de abstração, mas também um bom controle sobre as threads relacionadas. 

As tarefas permitem muito mais flexibilidade na organização do trabalho que você precisa fazer. Por exemplo, você pode definir continuar o trabalho, que deve ser feito depois que uma tarefa esteja completa. Isso pode diferenciar se uma tarefa foi executada com sucesso ou não. Você também pode organizar as tarefas em hierarquia onde uma tarefa pai pode criar novas tarefas filhas que pode criar dependências e assim o cancelamento da tarefa pai também cancela suas tarefas filhas. A tarefa não cria novos threads, em vez disso, gerencia com eficiência os threads do ThreadPool. As tarefas são executadas pelo TaskScheduler, que enfileira tarefas em threads.

### Trabalhando com o TaskScheduler

O trabalho de enfileirar tarefas nos threads  é realizado por um componente chamado agendador de tarefas, implementado pela classe TaskScheduler. Normalmente, você não trabalha diretamente com o agendador. Quando você inicia uma nova tarefa, se não estiver especificando nenhum agendador, ele usará um padrão. Há uma situação, no entanto, que você precisa usar o agendador ao usar tarefas e é quando você usa tarefas em um aplicativo Windows Forms ou WPF. Nestes tipo de aplicações, a interface do usuário poderá ser atualizada apenas pelo thread da interface do usuário (utilizando o método Invoke) senão congelará a tela para usuário, como abaixo:

```csharp

static int Soma(object imageOne, object imageTwo, object imageThree)
{
    return (int)imageOne + (int)imageTwo + (int)imageThree;
}

var tf = Task<int>.Factory;

// Load the three images asynchronously
var imageOne = tf.StartNew(() => { Thread.Sleep(100); return 10; });
var imageTwo = tf.StartNew(() => { Thread.Sleep(1000); return 50; });
var imageThree = tf.StartNew(() => { Thread.Sleep(50000); return 30; });

// When they’ve been loaded, blend them
var blendedImage = tf.ContinueWhenAll(
    new[] { imageOne, imageTwo, imageThree }, _ =>
    Soma(imageOne.Result, imageTwo.Result, imageThree.Result));

Task.WhenAll(imageOne, imageTwo, imageThree);

label1.Text = (int)imageOne + (int)imageTwo + (int)imageThree;
```

Para conseguir atualizar a inteface do usuário, você precisa chamar uma das sobrecargas StartNew ou ContinueWith que usa um parâmetro TaskScheduler e passa TaskScheduler.FromCurrentSynchronizationContext() como o valor para esse parâmetro. 

```csharp

var ui = TaskScheduler.FromCurrentSynchronizationContext();

// When they’ve been loaded, blend them
var blendedImage = tf.ContinueWhenAll(
    new[] { imageOne, imageTwo, imageThree }, _ =>
    Soma(imageOne.Result, imageTwo.Result, imageThree.Result));

// When we’re done blending, display the blended image
blendedImage.ContinueWith(_ =>
{
    label1.Text = blendedImage.Result.ToString();
}, ui);
```

Um exemplo um pouco mais complexo que utiliza o padrão:
- Task.Factory.StartNew(() => Método/Action, CancellationToken.None, TaskCreationOptions.None, TaskScheduler.FromCurrentSynchronizationContext());

```csharp

TaskScheduler uiScheduler = TaskScheduler.FromCurrentSynchronizationContext();
Task.Factory.StartNew(() =>
{
    for (int i = 0; i < 10; i++)
    {
        Task.Factory.StartNew(() =>
        {
            listBox1.Items.Add("Number cities in problem = " + i.ToString());
        }, CancellationToken.None, TaskCreationOptions.None, uiScheduler);

        System.Threading.Thread.Sleep(1000);
    }
}, CancellationToken.None, TaskCreationOptions.None, TaskScheduler.Default);
```
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/numbercities.png" alt="Image" width="300px" />
</p>

Criando a tarefa dessa maneira, ela será executada pelo thread da interface do usuário assim que o thread da interface do usuário puder processá-lo.

### Iniciando Tasks

Para criar uma tarefa que não retorna um valor, usamos uma classe Task do namespace System.Threading.Tasks. Ele contém alguns métodos e propriedades importantes que são úteis para gerenciar a operação da tarefa:

|     Propriedade    |     Descrição                                                                                                          |
|--------------------|------------------------------------------------------------------------------------------------------------------------|
|     CurrentId      |     Retorna o ID da   tarefa atualmente em execução.                                                                   |
|     Exception      |     Retorna os dados   não manipulados AggregateException, se houver, que causou o término da   execução da tarefa.    |
|     Factory        |     Retorna um objeto de fábrica que pode ser usado para criar e   configurar uma nova tarefa.                         |
|     ID             |     Obtém o ID de uma instância de tarefa específica.                                                                  |
|     IsCanceled     |     Obtém um valor booleano para determinar se uma tarefa é cancelada.                                                 |
|     IsCompleted    |     Obtém um valor booleano para determinar se uma tarefa foi concluída                                                |
|     IsFaulted      |     Obtém se a tarefa é concluída devido a uma exceção não tratada.                                                    |
|     Status         |     Obtém o status da   tarefa atual                                                                                   |
|     Result         |     Obtém o valor retornado pela operação assíncrona representada por   esta tarefa                                    |

|     Métodos            |     Descrição                                                                                                                                      |
|------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
|     ContinueWith()     |     Cria uma nova tarefa   que será iniciada de forma assíncrona quando a tarefa atual for concluída.                                              |
|     Delay()            |     Este método   estático cria uma tarefa que é marcada como concluída após o atraso   especificado.                                              |
|     Run()              |     Esse método   estático adiciona uma solicitação de trabalho no ThreadPool e retorna uma   tarefa                                               |
|     Start()            |     Inicia a tarefa   representada por esta instância.                                                                                             |
|     Wait()             |     Aguarda a   conclusão da tarefa representada por esta instância especificada para   concluir sua execução.                                     |
|     WaitAll()          |     Este método   estático aguarda a conclusão de todas as tarefas enviadas como parâmetros.                                                       |
|     WaitAny()          |      Este método estático aguarda a conclusão de   qualquer uma das tarefas enviadas como parâmetros.                                              |
|     WhenAll()          |     Este método   estático cria uma tarefa que é marcada como concluída quando todas as tarefas   enviadas como parâmetros são concluídas.         |
|     WhenAny()          |     Este método   estático cria uma tarefa que é marcada como concluída quando qualquer uma das   tarefas enviadas como parâmetros é concluída.    |

A propriedade estática Factory é do tipo TaskFactory e é usada para criar novas tarefas. A tabela abaico descreve alguns dos métodos mais comuns.


|     Métodos            |     Descrição                                                                                                                                               |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     ContinueWhenAll    |     Cria uma tarefa   que inicia quando todas as tarefas enviadas como parâmetros são concluídas.                                                           |
|     ContinueWhenAny    |     Cria uma tarefa   que inicia quando qualquer uma das tarefas enviadas como parâmetros é   concluída.                                                    |
|     FromAsync          |     Vários métodos sobrecarregados usados para trazer o código APM antigo   para o novo modelo TAP, envolvendo uma tarefa em torno da chamada assíncrona    |
|     StartNew           |     Vários métodos sobrecarregados usados para criar uma tarefa e   iniciá-la.                                                                              |

A tarefa é uma parte importante da programação assíncrona e é executada em um thread ThreadPool. Geralmente, uma expressão lambda é usada para especificar o trabalho que a Tarefa deve executar.

Existem duas classes de tarefas: 
- **Task**: é usado quando você executa um método como uma tarefa e não possui valor de retorno
- **Task**```<TResult>```: é usado quando você executa uma função como uma tarefa com valor de retorno.

Você pode criar uma tarefa de várias maneiras:
- **Pelo método estático TaskFactory.StartNew**: esse método cria e inicia as tarefas. Por razões de desempenho, o método StartNew() é o mecanismo recomendado pois iniviam a tarefa imediatamente
- **Pelo método estático Task.Run**:  esses método cria e inicia as tarefas. Este é um invólucro simplificado para TaskFactory.StartNew, mas com mais eficiência.
- **Pelo método de instância Task**: esse método é indicado em situações em que a criação e programação da tarefa devem ser separadas. Quando o objeto Task é instanciado é dado o status Created e a tarefa não é  executada imediatamente. Para iniciar a tarefa você deve chamar o método Start.
- **Por métodos de continuação**: esses são Task.ContinueWith, Task.WhenAll, Task.WhenAny, TaskFactory.ContinueWhenAll, TaskFactory.ContinueWhenAny.

### MÉTODO TASKFACTORY.STARTNEW  

O TaskFactory.StartNew oferece uma grande flexibilidade. Ao criar uma nova tarefa, você precisa especificar pelo menos o método ou a função que deseja executar como tarefa. Além disso, você pode especificar opções para criar a tarefa, um token de cancelamento e um planejador que enfileire tarefas em threads. (Os agendadores são discutidos na próxima seção e o cancelamento será discutido mais adiante neste capítulo na seção "Trabalhando com cancelamentos".)

A enumeração TaskCreationOptions descreve as opções para criar tarefas. Essa enumeração é decorada com o FlagsAttribute, o que significa que essas opções podem ser combinadas. A tabela abaixo descreve as opções

|     Nome   do Membro    |     Descrição                                                                                                                                                                                                                                                                       |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     None                |     Comportamento padrão.                                                                                                                                                                                                                                                           |
|     PreferFairness      |     As tarefas devem   ser agendadas de maneira justa. O resultado pretendido é FIFO , ou seja, tarefas   agendadas mais cedo terão uma chance de serem executadas mais cedo, e as   tarefas agendadas mais tarde serão executadas mais tarde.                                      |
|     LongRunning         |     Isso é usado para especificar que a tarefa levará muito tempo para   ser concluída. Esta é apenas uma dica e o resultado será uma assinatura, que permite   que o planejador crie mais threads para executar as tarefas do que o número   disponível de threads de hardware.    |
|     AttachedToParent    |     A tarefa recém-criada é anexada à tarefa pai na hierarquia.                                                                                                                                                                                                                     |
|     DenyChildAttach     |     Especifica que nenhuma tarefa filho pode ser anexada à tarefa atual.   Se você tentar anexar uma tarefa filho a essa tarefa recém-criada, um InvalidOperationException   será lançada.                                                                                          |
|     HideScheduler       |     Especifica que o planejador atual não deve ser usado ao criar novas   tarefas a partir desta tarefa recém-criada. Essas novas tarefas devem usar Default    como o planejador atual quando elas   são criadas                                                                   |

Por razões de desempenho, o método StartNew da classe TaskFactory deve ser o mecanismo preferido para criação e programação de tarefas pois, ao utilizar o método StartNew(), a tarefa é iniciada imediatamente. Para iniciar uma tarefa utilizando o método StartNew  você pode:
- **Usar TaskFactory**

```csharp
static void FazerAlgo()
{
    Console.WriteLine("executando uma tarefa => FazerAlgo()");
}

TaskFactory tf = new TaskFactory();
Task t = tf.StartNew(FazerAlgo);
```

- **Usar classe Task** 

```csharp
Task t1 = Task.Factory.StartNew(() => FazerAlgo());
Task t2 = Task.Factory.StartNew(FazerAlgo);
```


	Abaixo um exemplo mais prático que reutiliza uma tarefa usando Task.Factory.StartNew

```csharp
static void myMethod()
{
    Console.WriteLine("Hello From My Task");
    for (int i = 0; i < 10; i++)
    {
        Console.Write("{0} ", i);
    }
    Console.WriteLine();
    Console.WriteLine("Bye From My Task");
}

//initialize and Start mytask and assign
//a unit of work in the body of lambda exp
Task mytask = Task.Factory.StartNew(new Action(myMethod));
mytask.Wait(); //Wait until mytask finish its job

Console.WriteLine("Hello From Main Thread");
```

Use  ```Task<T>.Factory.StartNew ``` para retornar um valor de um método Task:

```csharp
static int myMethodreturnvalue()
{
    Console.WriteLine("Hello from myTask<int>");
    Thread.Sleep(1000);
    return 10;
}
Task<int> myTaskreturnvalue = Task<int>.Factory.StartNew(myMethodreturnvalue);
Console.WriteLine("Hello from Main Thread returns value");
//Wait the main thread until myTaskreturnvalue is finished
//and returns the value from myTaskreturnvalue operation (myMethod)
int i = myTaskreturnvalue.Result;
Console.WriteLine("myTask has a return value = {0}", i);
Console.WriteLine("Bye From Main Thread returns value");
```

Crie uma ```Task<T>``` e inicie-a imediatamente chamando o método StartNew. No .NET 4.0, é preferível usar a ```Task<T>.Factory.StartNew``` para criar e iniciar uma tarefa porque economiza custos de desempenho, enquanto que a ```Task<T>(...)```. Start() consome mais custos de desempenho para criar e iniciar iniciando uma tarefa.

### MÉTODO ESTÁTICO TASK.RUN

Com a classe de Task, ao invés de invocar o método Start(), você pode invocar o método RunSynchronously(). Desta forma, a tarefa é iniciada também, mas ela está sendo executada na thread atual do chamador, o chamador precisa esperar até que a tarefa termine. Por padrão, a tarefa é executada de forma assíncrona.

O Task.Run() retorna e executa uma tarefa atribuindo uma unidade de trabalho na forma de um método ("myMethod"). No .NET 4.5, é preferível usar o Task.Run porque gerencia o Task com mais eficiência do que o Task.Factory.StartNew. Isso de forma alguma obsoleta o Task.Factory.StartNew, mas deve ser simplesmente considerado uma maneira rápida de usar o Task.Factory.StartNew sem a necessidade de especificar vários parâmetros. De fato, o Task.Run é realmente implementado em termos da mesma lógica usada para Task.Factory.StartNew, apenas transmitindo alguns parâmetros padrão. Quando você passa uma ação para Task.Run:

```csharp
Task.Run(someAction);
```

isso é exatamente equivalente a:

```csharp
Task.Factory.StartNew(someAction, CancellationToken.None, TaskCreationOptions.DenyChildAttach, TaskScheduler.Default);
```
```csharp
//initialize and Run mytask and assign
//a unit of work in form of 'myMethod()'
Task mytask = Task.Run(new Action(myMethod));
mytask.Wait(); //Wait until mytask finish its job

Task mylamnbdaTask = Task.Run(() =>
                    {
                        Console.WriteLine("Hello From My Task");
                        for (int i = 0; i < 10; i++)
                        {
                            Console.Write("{0} ", i);
                        }
                        Console.WriteLine();
                        Console.WriteLine("Bye From My Task");
                    });

mylamnbdaTask.Wait(); //Wait until mytask finish its job

Console.WriteLine("Hello From Main Thread");
Console.ReadKey();
```

A expressão lambda é mais comumente usada para atribuir um método anônimo a Task.Run(). O myTask executará o método anônimo em uma tarefa separada.

Use ```Task.Run<int>``` para retornar um valor do método Task:

```csharp
Task<int> myTaskreturnvalue = Task.Run<int>(new Func<int>(myMethodreturnvalue));
Console.WriteLine("Hello from Main Thread returns value");
//Wait for the main thread until myTask is finished
//and return the value from myTask operation (myMethod)
int valor = myTaskreturnvalue.Result;
Console.WriteLine("myTask has a return value = {0}", valor);
Console.WriteLine("Bye From Main Thread returns value");
```

O ```Task.Run<int>()``` pega um delegado ```Func<int>``` para fazer referência a um método que retorna um valor inteiro. Este método é executado por uma tarefa e um valor é retornado usando a propriedade Result.

Use a expressão lambda para retornar um valor do método de uma tarefa.

```csharp
Task<int> mylamnbdaTaskreturnvalue = Task.Run<int>(() =>
                        {
                            Console.WriteLine("Hello from myTask<int>");
                            Thread.Sleep(1000);
                            return 10;
                        });
```

Se utilizar a palavra-chave Var não é necessário declarar o tipo retornado em Task.Run. A palavra-chave Var detecta o tipo de ```Task<T>``` procurando no valor de retorno da expressão lambda.

```csharp
var myTask = Task.Run(() =>
                        {
                            Console.WriteLine("Hello from myTask<int>");
                            Thread.Sleep(1000);
                            return 10;
                        });
```

A expressão Lambda pode ser usada para definir uma unidade de trabalho para a ```Task<int>```. E, dentro da expressão lambda, seu valor de retorno deve corresponder ao tipo de ```Task<T>```.

### Tarefa aninhada (Nested Task)

Uma tarefa aninhada é apenas uma instância de tarefa criada no delegado do usuário de outra tarefa. Uma tarefa filho é uma tarefa aninhada criada com a opção AttachedToParent. Uma tarefa pode criar qualquer número de tarefas filho e/ou aninhadas, limitadas apenas pelos recursos do sistema. O exemplo a seguir mostra uma tarefa pai que cria uma tarefa aninhada simples. Toda tarefa aninhada é por padrão uma tarefa filho desanexada. Ele roda independentemente de seu pai

```csharp
Task outer = Task.Run(() =>
{
    Console.WriteLine("Hi I'm outer task ");
    Task inner = Task.Run(() =>
    {
        Console.WriteLine("Hi I'm inner task");
        Thread.Sleep(2000);
        Console.WriteLine("By from inner task");
    });
    Thread.Sleep(500);
    Console.WriteLine("By from outer task");
});
outer.Wait();
```

Podemos criar uma tarefa interna, tanto quanto desejamos. Mas as tarefas internas e externas serão executadas independentemente uma da outra. Quando uma tarefa externa concluir sua execução, ela sairá e será sincronizada com o thread principal.

### Tarefa filho anexada ao pai

Uma tarefa filho aninhada pode se conectar ao pai usando a opção AttachedToParent. A tarefa pai não pode terminar sua execução até que todas as tarefas filho anexadas concluam sua execução

```csharp
Task outer = new Task(() =>
{
    Console.WriteLine("ToParent: Hi I'm outer task ");
    //AttachedToParent only available with new Task()
    Task inner = new Task(() =>
    {
        Console.WriteLine("ToParent: HI I'm inner task");
        Thread.Sleep(2000);
        Console.WriteLine("ToParent: By from inner task");
    }, TaskCreationOptions.AttachedToParent);

    inner.Start();
    Thread.Sleep(500);
    Console.WriteLine("ToParent: By from outer task");
});
outer.Start();
outer.Wait();
```

É importante não usar "Task.Run ()" ao criar uma tarefa filho que depende do pai. No trecho de código acima, uma nova tarefa aninhada foi criada e anexada ao pai usando a propriedade "AttachedToParent" como o segundo argumento de "new Task()". Um exemplo de tarefas aninhadas utilizando TaskFactory:

```csharp
Task<Int32[]> parent = Task.Run(() =>
{
    var results = new Int32[3];
    TaskFactory tf = new TaskFactory(TaskCreationOptions.AttachedToParent,
    TaskContinuationOptions.ExecuteSynchronously);
    tf.StartNew(() => results[0] = 0);
    tf.StartNew(() => results[1] = 1);
    tf.StartNew(() => results[2] = 2);
    return results;
});
var finalTask = parent.ContinueWith(
parentTask => {
    foreach (int i in parentTask.Result)
        Console.WriteLine(i);
});
finalTask.Wait();
```

### MÉTODO DE INSTÂNCIA TASK

Quando o objeto Task é instanciado, a tarefa não será executada imediatamente. Em vez disso, a ela é dado o status Created. A tarefa é, então iniciada pela chamada do método Start() da classe Task, sendo indicado em situações em que a criação e programação da tarefa devem ser separadas.

O construtor Task lhe dá mais flexibilidade, pois ao iniciar uma tarefa, uma instância da classe Task pode ser criada e o código que deve ser executado pode ser atribuído com uma Action ou delegate ```Action<object>``` tanto sem parâmetro como com um parâmetro object. Isto é semelhante ao que você viu na classe Thread. 

```Tarefa mytask = new Task (actionMethod);```

Onde:
1.	**actionMethod**: é um método que possui um tipo de retorno nulo e não aceita parâmetros de entrada; em outras palavras, há um delegado "Action" no parâmetro do construtor Task. 
2.	**Task**: possui um total de 8 construtores sobrecarregados, mas geralmente trabalhamos com o primeiro construtor sobrecarregado que possui um delegado "Action" em seu parâmetro de entrada.

```csharp
private static void myMethod()
{
    Console.WriteLine("Hello From My Task");
    for (int i = 0; i < 10; i++)
    {
        Console.Write("{0} ", i);
    }
    Console.WriteLine();
    Console.WriteLine("Bye From My Task");
}

//initialize mytask and assign a unit of work in form of 'myMethod()'
Task myTask = new Task(myMethod);
myTask.Start();// Start the execution of mytask
myTask.Wait(); //Wait until mytask finish its job

Console.WriteLine("Bye From Main Thread");
```

Sabemos que o Task executa nos threads de segundo plano de um pool de threads. Portanto, é importante escrever um método "Wait()", caso contrário, o programa será encerrado assim que o Main Thread terminar sua execução.

### ```Task<Result>```

A ```Task<Result>``` é usada com operações assíncronas que retornam um valor. A classe ```Task<Result>``` é encontrada no namespace System.Threading.Task e herda da classe Task.

```csharp
static int myMethodreturnvalue()
{
    Console.WriteLine("Hello from myTask<int>");
    Thread.Sleep(1000);
    return 10;
}

Task<int> myTaskreturnvalue = new Task<int>(myMethodreturnvalue);
myTaskreturnvalue.Start(); //start myTask
Console.WriteLine("Hello from Main Thread returns value");
//Wait the main thread until myTaskreturnvalue is finished
//and returns the value from myTaskreturnvalue operation (myMethod)
int i = myTaskreturnvalue.Result;
Console.WriteLine("myTask has a return value = {0}", i);

```

A ```Task<int>``` informa à operação da tarefa para retornar um valor inteiro. myTask.Result; é uma propriedade que retorna um valor quando a tarefa é concluída e bloqueia a execução de um thread de chamada (nesse caso, seu thread principal) até que a tarefa conclua sua execução.

### TaskStatus

|     Situação                         |     Enum    |     Descrição                                                                                                                                                                                                                                                                |
|--------------------------------------|-------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     Canceled                         |     6       |     A tarefa   reconheceu o cancelamento lançando uma OperationCanceledException com seu   próprio CancellationToken enquanto o token estava no estado sinalizado ou o   CancellationToken da tarefa já estava sinalizado antes que a tarefa começasse   a ser executada.    |
|     Created                          |     0       |     A tarefa foi   inicializada, mas ainda não foi agendada.                                                                                                                                                                                                                 |
|     Faulted                          |     7       |     A tarefa foi concluída   devido a uma exceção sem tratamento.                                                                                                                                                                                                            |
|     RanToCompletion                  |     5       |     A execução da   tarefa foi concluída com êxito.                                                                                                                                                                                                                          |
|     Running                          |     3       |     A tarefa está em   execução, mas ainda não foi concluída.                                                                                                                                                                                                                |
|     WaitingForActivation             |     1       |     A tarefa está   aguardando para ser ativada e agendada internamente pela infraestrutura do   .NET Framework.                                                                                                                                                             |
|     WaitingForChildrenToComplete     |     4       |     A tarefa terminou   de ser executada e está aguardando implicitamente a conclusão de tarefas   filho anexadas.                                                                                                                                                           |
|     WaitingToRun                     |     2       |     A tarefa foi agendada para execução, mas ainda não começou a ser   executada.                                                                                                                                                                                            |

```csharp
Task t3 = new Task(myMethod);
t3.Start();

Task<int>[] tarefas = new Task<int>[2];
tarefas[0] = new Task<int>(() => { return 34; });

var situacao = tarefas[0].Status;
Console.WriteLine("Status == " + situacao); //Status == Created

tarefas[0].Start();
situacao = tarefas[0].Status;
Console.WriteLine("Status == " + situacao); //Status == WaitingToRun

```

Chamar Task.Start em uma situação que não seja Created pode levar a várias exceções, como InvalidOperationException: 'Start não pode ser chamado em uma tarefa estilo promessa.':

```csharp
static async Task FazerAlgo()
{
    await Task.Delay(TimeSpan.FromSeconds(3));
}

var tarefa = FazerAlgo();
Console.WriteLine("Status == " + tarefa.Status); //Status == WaitingForActivation
tarefa.Start();
```
Ou como InvalidOperationException: 'Start não pode ser chamado em uma tarefa já concluída.:

```csharp
static async Task TarefaConcluida()
{
    Console.WriteLine("Tarefa realizada");
}

var tarefaconcluida = TarefaConcluida();
Console.WriteLine("Status == " + tarefaconcluida.Status); //Status == RanToCompletion
tarefaconcluida.Start();

TaskStatus  == RanToCompletion  >>System.InvalidOperationException: 'Start não pode ser chamado em uma tarefa já concluída.'
```

As tarefas são executadas de forma assíncrona em um thread do conjunto de threads. O conjunto de threads contém threads em segundo plano; portanto, quando a tarefa está em execução, o thread principal pode encerrar o aplicativo antes que a tarefa seja concluída. Para sincronizar a execução do thread principal e as tarefas assíncronas, usamos o método Wait.

### Aguarde uma ou mais tarefas

O método Wait bloqueia a execução de um thread de chamada até que a execução de uma tarefa especificada seja concluída. A seguir, são apresentados métodos importantes de espera que ajudam a sincronizar um thread principal com as Tarefas.

|     Metodos                        |     Descrição                                                                                                                                                                                                                 |
|------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     Wait()                         |     Bloqueia o thread de chamada até que a tarefa   especificada conclua sua execução.                                                                                                                                        |
|                                    |     Task myTask = Task.Run(() => {   Thread.Sleep(1000);}); //1 Sec  <br>   myTask.Wait();                                                                                                                                        |
|     Wait     (milissegundos)       |     Bloqueia a execução de um thread de chamada até a   tarefa especificada terminar ou um intervalo de tempo limite decorrido.                                                                                               |
|                                    |     Task myTask = Task.Run(() => {   Thread.Sleep(2000);}); //2 Sec  <br>   Task myTask2 = Task.Run(() => {   Thread.Sleep(500);}); //1/2 Sec   <br>  myTask.Wait(1000);// wait for 1 sec  <br>   myTask2.Wait(1000);// wait for 1 sec    |
|     WaitAll()                      |     Bloqueia a execução de um thread de chamada até   que todas as tarefas especificadas concluam sua execução. Todos os objetos de   tarefa devem ser referenciados em uma única matriz.                                     |
|                                    |     Task myTask1 = Task.Run(() => {   Thread.Sleep(100); }); //1/10 Sec  <br>   Task myTask2 = Task.Run(() => {   Thread.Sleep(500); }); //1/2 Sec  <br>   Task[] allTasks = { tsk1, tsk2 };  <br>   Task.WaitAll(allTasks);              |
|     WaitAll     (milissegundos)    |     Bloqueia a execução de um thread de chamada até   que todas as tarefas especificadas terminem ou que um intervalo de tempo   limite termine.                                                                              |
|                                    |     Task myTask1 = Task.Run(() => {   Thread.Sleep(500); }); //1/2 Sec  <br>   Task myTask2 = Task.Run(() => {   Thread.Sleep(2000); }); //2 Sec   <br>  Task[] allTasks = { tsk1, tsk2 };   <br>  Task.WaitAll(allTasks, 1200);          |
|     WaitAny()                      |     Bloqueia a execução de um thread de chamada até   que a qualquer  tarefa de uma coleção   de tarefas conclua sua execução.                                                                                                |
|                                    |     Task myTask1 = Task.Run(() => {   Thread.Sleep(1000); }); //1 Sec  <br>   Task myTask2 = Task.Run(() => {   Thread.Sleep(500); }); //1/2 Sec  <br>   Task[] allTasks = { tsk1, tsk2 };   <br>  Task.WaitAny(allTasks);                |
|     WaitAny (milissegundos)        |     Bloqueia a execução de um thread de chamada até   que qualquer tarefa de uma coleção de tarefas seja concluída ou que um   intervalo de tempo limite termine.                                                             |
|                                    |     Task myTask1 = Task.Run(() => {   Thread.Sleep(500); }); //1/w Sec  <br>   Task myTask2 = Task.Run(() => {   Thread.Sleep(2000); }); //2 Sec  <br>   Task[] allTasks = { tsk1, tsk2 };  <br>   Task.WaitAny(allTasks, 1200);          ||


É comum para uma operação assíncrona, na conclusão, invocar uma segunda operação e passar os dados para ela. Na biblioteca Task.Parallel, a mesma funcionalidade é fornecida por tarefas de continuação. Uma tarefa de continuação é uma tarefa assíncrona que é invocada por outra tarefa (conhecido como a antecedente), quando ela termina.

### MÉTODOS DE CONTINUAÇÃO

Em algumas situações, você não pode transformar tudo em tarefas sem interromper seu aplicativo. Você precisa cuidar das dependências impostas pelo seu algoritmo. Se você tiver dependências entre tarefas, como não pode iniciar a etapa 3 antes que as etapas 1 e 2 sejam concluídas, poderá usar alguns dos mecanismos de continuação disponíveis no TPL.

A seguir, estão quatro cenários principais:
- **Parallel.Invoke**:  Tarefas sendo executadas independentes um do outro.
- **Task.ContinueWith**: Uma tarefa só pode ser executada após o término de outra tarefa.
- **Task.Factory.ContinueWhenAll**: Uma tarefa é executada somente após o término de várias outras tarefas.
- **Task.Factory.ContinueWhenAny**: Uma tarefa é executada quando qualquer tarefa, de várias outras tarefas, terminar.

### Parallel.Invoke

Conforme discutido, as tarefas são abstrações que representam operações assíncronas executadas por threads. Embora sejam mais leves que os threads, às vezes você só precisa de uma abstração melhor para realizar esse tipo de trabalho multitarefa. É por isso que a Microsoft criou a classe Parallel. Esta classe faz parte do namespace System.Threading.Tasks. Esta classe possui três métodos estáticos, conforme descrito na tabela abaixo.

|     Método     |    Descrição               |
|----------------|--------------------------------------------------------|
|     For        |     Semelhante ao loop for, mas as iterações podem   ser executadas em paralelo. Existem 12 sobrecargas para esse método, algumas   delas aceitando um parâmetro ParallelOptions, outras usando ParallelLoopState   para controlar o loop.          |
|     ForEach    |     Semelhante a um loop foreach, mas as iterações   podem ser executadas em paralelo. Existem 20 sobrecargas para esse método,   algumas delas aceitando um parâmetro ParallelOptions, outras usando   ParallelLoopState para controlar o loop.    |
|     Invoke     |     Este método tentará executar as ações fornecidas   em paralelo. Existem duas sobrecargas para esse método, ambas aceitando uma   matriz de delegados Actions como execute. Uma das sobrecargas aceita um   parâmetro ParallelOptions            |


Como você pode ver, os três métodos mencionam a possibilidade de executar em paralelo, mas eles não garantem isso. O paralelismo envolve pegar uma determinada tarefa e dividi-la em um conjunto de tarefas relacionadas que podem ser executadas simultaneamente. Isso também significa que você não deve analisar seu código para substituir todos os seus loops por loops paralelos. Você deve usar a classe Parallel apenas quando seu código não precisar ser executado sequencialmente.

O aumento do desempenho com o processamento paralelo ocorre apenas quando você tem muito trabalho a ser executado que pode ser executado em paralelo. Para conjuntos de trabalho menores ou para trabalhos que precisam sincronizar o acesso a recursos, o uso da classe Parallel pode prejudicar o desempenho. A melhor maneira de saber se isso funcionará na sua situação é medir os resultados.

O resultado da execução do dessa implementação abaixo é imprevisível, o que significa que os métodos podem ser executados em qualquer ordem, mas, considerando a natureza independente das etapas, não deve importar.

```csharp
static void Step1() { Thread.Sleep(1000); Console.WriteLine("Step1"); }
static void Step2() { Thread.Sleep(200); Console.WriteLine("Step2"); }
static void Step3() { Thread.Sleep(800); Console.WriteLine("Step3"); }

Step1(); Step2(); Step3(); //Step1  Step2  Step3
Parallel.Invoke(Step1, Step2, Step3); //Step2  Step3  Step1
```


Para executar o Parallel.Invoke com  passagem de parâmetros e retorno de função siga o padrão abaixo:

```csharp
private static string UpdateLabel(string text)
{
    Console.WriteLine(text); // Stop, Walk
    return "Voltei do Invoke";
}

string resultado ="";
Parallel.Invoke(() => { resultado = UpdateLabel("Stop, Walk"); });
Console.WriteLine(resultado); // Voltei do Invoke

Parallel.For

Veja agora um exemplo de como pode ser implementado com o Parallel.For:

static double DoIntensiveCalculations()
{
    // We are simulating intensive calculations 
    // by doing nonsens divisions 
    double result = 100000000d;
    var maxValue = Int32.MaxValue;
    for (int i = 1; i < maxValue; i++)
    {
        result /= i;
    }

    return result + 10d;
}


static void RunParallelFor() 
{
    double result = 0d;

    // Here we call same method several times in parallel. 
    Parallel.For(0, NUMBER_OF_ITERATIONS, i => {
        result += DoIntensiveCalculations();
    });

    // Print the result
    Console.WriteLine("The result is {0}", result);
}
```


Como você deve ter adivinhado, se você executar o código anterior, obtém um resultado incorreto pelo mesmo motivo que fez antes: condições da corrida. Para resolver o problema, você deve cuidar disso usando resultados provisórios (interim results). Você pode usar uma sobrecarga do método Parallel.For para resolver esse problema:

```csharp
public static ParallelLoopResult For<TLocal>(int fromInclusive, int toExclusive, Func<TLocal> localInit, Func<int, ParallelLoopState, TLocal, TLocal> body, Action<TLocal> localFinally)

static void RunParallelForCorrected() 
{
    double result = 0d;

    // Here we call same method several times. 
    //for (int i = 0; i < NUMBER_OF_ITERATIONS; i++) 
    Parallel.For(0, NUMBER_OF_ITERATIONS,
        // Interim resul = 0d
        () => 0d,
        //    result += DoIntensiveCalculations();
        (i, state, interimResult) => interimResult + DoIntensiveCalculations(),
        // Final step after the calculations 
        // we add the result to the final result
        (lastInterimResult) => result += lastInterimResult
    );
    // Print the result
    Console.WriteLine("The result is {0}", result);
}
```

### Parallel.Foreach

Parallel.Foreach é usado para iterar um loop foreach em vários threads e processadores. Na maioria dos casos, o loop Parallel.Foreach é muito mais rápido que um loop foreach normal

```csharp
int[] data = { 1, 2, 3, 4, 5 };
Parallel.ForEach<int>(data, (d) =>
{
    Console.WriteLine(d);
});
```


Tente resistir ao desejo de transformar todos os seus loops foreach e foreach em seus equivalentes paralelos. Se você fizer isso, corre o risco de quebrar seu aplicativo. Como você viu no exemplo, foi fácil fazer exatamente isso. Se você sabe que as iterações são completamente independentes umas das outras e pode evitar as condições da corrida, então, por todos os meios, faça isso. Mas são grandes as chances de que nem todos os seus loops sejam tão simples, portanto, sempre é recomendável um pouco de análise e teste.

### ParallelLoopResult

ParallelLoopState é usado como um parâmetro de entrada para alguns dos métodos For e ForEach. Possui dois métodos, Stop e Break, que você pode usar para interromper prematuramente a execução de um loop. Se você usa o Break em um método For, está instruindo o loop a parar de executar todas as iterações com um iterador maior que o da iteração atual.

```csharp
ParallelLoopResult loopparalelo = Parallel.
For(0, 1000, (int i, ParallelLoopState loopState) =>
{
    if (i == 500)
    {
        Console.WriteLine("Breaking loop");
        loopState.Break();
    }
    return;
});
```

Ao interromper o loop paralelo, a variável resultante tem um valor IsCompleted false e um LowestBreakIteration de 500. Quando você usa o método Stop, o LowestBreakIteration é nulo.

### Task.ContinueWith

O método Task.ContinueWith é usado para criar cadeias de várias tarefas. Cada próxima tarefa em uma cadeia não será agendada para execução até que a tarefa atual seja concluída com êxito, com falha devido a uma exceção não tratada ou com saída antecipada devido ao cancelamento.

Podemos criar continuações usando o método Task.ContinueWith que tem um parâmetro do tipo Task, onde pode-se acessar informações sobre a tarefa de origem (antecedente).As continuações são relativamente fáceis de utilizar, e também são muito eficientes e flexíveis. Por exemplo, você pode:
- Passar dados da antecessora para a continuação;
- Especificar as condições precisas em que a continuação será invocada ou não invocada;
- Cancelar uma continuação antes que ela comece ou cooperativamente enquanto ela estiver em execução.
- Fornecer dicas sobre como a continuação deve ser agendada;
- Invocar várias continuações da mesma antecessora.
- Invocar uma continuação quando todas ou qualquer uma das diversas antecessoras for concluída.
- Encadear continuações uma após a outra a qualquer comprimento arbitrário;
- Usar uma continuação para manipular exceções lançadas pela antecessora;

O exemplo a seguir mostra o padrão básico, (por motivos de clareza, o tratamento de exceção é omitido).

```csharp
Task tarefaFactory = Task.Factory.StartNew(() =>
{
    Thread.Sleep(100);
    Console.WriteLine("tsk1");
});

// A continuacao. Seu delegate toma a tarefa antecedente
// como um argumento e pode retornar um tipo diferente
Task continuacao = tarefaFactory.ContinueWith((antecedent) =>
{
    Thread.Sleep(500);
    Console.WriteLine("tsk2");
});

continuacao.Wait();
```

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/tsktsk.png" alt="Image" width="300px" />
</p>

O método tarefaFactory.ContinueWith executa e retorna uma nova tarefa quando o tarefaFactory concluir sua execução. Aqui o parâmetro antecedent do método ContinueWith é a referência de tarefaFactory. Esse antecedent pode ser utilizado no corpo de uma expressão lambda. Por exemplo, se tarefaFactory retornar um valor, usando antecedent o valor de retorno poderá ser usado no corpo de uma expressão lambda.

O método continuacao.Wait(); deve esperar a continuacao concluir sua execução, e sua execução será iniciada quando o tarefaFactory concluir sua execução. Portanto, continuacao.Wait() deve aguardar todas as tarefas que foram encadeadas com ele.

```csharp
> git clone https://github.com/shyoutarou/proffy.git 
```
O ```Task<TResult>``` pode ser utilizável com continuação. Tal ```Task<TResult>``` retorna um valor para que uma nova tarefa em uma cadeia possa usá-lo.

```csharp
// A tarefa antecedente. Pode tambem ser criada com Task.Factory.StartNew ou Task.Run
Task<DayOfWeek> tarefaA = new Task<DayOfWeek>(() => DateTime.Today.DayOfWeek);
Task<DayOfWeek> tarefaB = Task<DayOfWeek>.Run(() => DateTime.Today.AddDays(1).DayOfWeek);

// A continuacao. Seu delegate toma a tarefa antecedente
// como um argumento e pode retornar um tipo diferente
Task<string> continuacao = tarefaA.ContinueWith((antecedent) =>
{
    return String.Format("Hoje é {0} ", antecedent.Result);
});

// Iniciar a antecedente
tarefaA.Start();
//Task.WhenAll(tarefaA, tarefaB);
Task.WaitAll(tarefaA, tarefaB);

// Usar o resultada da continuacao
Console.WriteLine(continuacao.Result + " e Amanhã é " + tarefaB.Result); 
```

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/thursday.png" alt="Image" width="400px" />
</p>


Utilizando somente ContinueWith a única garantia que você tem ao executar é que a continuacao é executada após a tarefaA. Nada pode ser dito sobre quando a tarefaB será executada. A última linha do código Task.WaitAll, garante a execução dos dois métodos tarefaA e tarefaB para coletar os resultados. Sem ele, o método Main retorna e o aplicativo pode não ter a chance de executar as tarefas. Você não precisa aguardar a tarefaA porque a continuacao é iniciada somente após a tarefaA terminar.

Invés do método Task.WaitAll poderia ser utilizao també o método Task.WhenAll que aguarda assincronamente múltiplas operações assíncronas que são representadas através de uma coleção de tarefas. A aplicação de WhenAll retorna uma única tarefa que não está completa até que cada tarefa na coleção seja concluída. As tarefas parecem ser executadas em paralelo, mas não são criados novas threads.

### Task.Factory.ContinueWhenAll

Também é possível criar uma continuação multitarefa que será executada quando qualquer uma ou todas as tarefas de um array de tarefas tiverem sido completadas, como mostrado a seguir:

```csharp
Task<int>[] tarefas = new Task<int>[2];
tarefas[0] = new Task<int>(() =>
{
    // faz alguma coisa...  
    return 34;
});

tarefas[1] = new Task<int>(() =>
{
    // faz alguma coisa...  
    return 8;
});

var continuation = Task.Factory.ContinueWhenAll(
                tarefas,
                (antecedents) =>
                {
                    int resposta = tarefas[0].Result + tarefas[1].Result;
                    Console.WriteLine("A resposta é {0}", resposta);
                });

tarefas[0].Start();
tarefas[1].Start();
continuation.Wait();
```
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/continuation.png" alt="Image" width="300px" />
</p>


A chamada ContinueWhenAll tem como primeiro parâmetro uma matriz de tarefas e, como segundo parâmetro, um delegado para executar quando todas as tarefas terminarem. Ele retorna uma nova tarefa, que você pode usar para aguardar a conclusão de todas as tarefas. O delegado assume como parâmetro a matriz de tarefas que estava aguardando. A continuação é por si só uma tarefa e não bloqueia a thread na qual ela é iniciada. Use o método Wait para bloquear até a tarefa da continuação terminar. 

Uma continuação é criada no estado WaitingForActivation e, portanto, só pode ser iniciada por sua tarefa antecedente. Chamar Task.Start em uma continuação no código do usuário levanta uma exceção System.InvalidOperationException.
 
 <p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/semtratamentp.png" alt="Image" width="100%" />
</p>

### Task.Factory.ContinueWhenAny

Ao chamar ContinueWhenAny, você cria uma tarefa que executa o delegado após a conclusão de qualquer tarefa da lista. O delegado toma como parâmetro a tarefa concluída. Se a tarefa concluída retornar algo, você poderá obter esse valor da propriedade previousTask.Result. Esse cenário é bastante comum quando você possui alguns serviços redundantes e se preocupa apenas com o valor recuperado pelo mais rápido.

```csharp
static void Step1() { Thread.Sleep(1000); Console.WriteLine("Step1"); }
static void Step2() { Thread.Sleep(200); Console.WriteLine("Step2"); }
static void Step3() { Thread.Sleep(800); Console.WriteLine("Step3"); }

static void Metodos_ContinueWhenAll()
{
    Task step1Task = Task.Run(() => Step1());
    Task step2Task = Task.Run(() => Step2());
    Task step3Task = Task.Factory.ContinueWhenAny(
        new Task[] { step1Task, step2Task },
        (previousTask) => Step3());

    step3Task.Wait();
}

```

### TaskContinuationOption

TaskContinuationOption é uma enumeração usada para especificar quando uma tarefa em uma cadeia contínua é executada. A seguir, estão algumas das enumerações mais comuns para TaskContinuationOption:


|     Opções                   |     Descrição                   |
|------------------------------|---------------------------------|
|     OnlyOnFaulted            |     Especifica que a tarefa de continuação deve ser   agendada apenas se seu antecedente lançou uma exceção não tratada.                                                                              |
|     NotOnFaulted             |     Especifica que a tarefa de continuação deve ser   agendada se seu antecedente não lançar uma exceção não tratada.                                                                                 |
|     OnlyOnCanceled           |     Especifica que a continuação deve ser agendada   apenas se seu antecedente foi cancelado. Uma tarefa será cancelada se sua   propriedade Task.Status após a conclusão for TaskStatus.Canceled.    |
|     NotOnCanceled            |     Especifica que a tarefa de continuação deve ser   agendada se seu antecedente não tiver sido cancelado.                                                                                           |
|     OnlyOnRanToCompletion    |     Especifica que a tarefa de continuação deve ser   agendada se seu antecedente for concluído.                                                                                                      |
|     NotOnRanToCompletion     |     Especifica que a tarefa de continuação deve ser   agendada se seu antecedente não for executado até a conclusão.                                                                                  |
                                                                                 |

```csharp
Task<string> tsk1 = Task.Run(() =>
{
    throw new Exception();
    Console.WriteLine("tsk1 ran");
    Thread.Sleep(100);
    return "Ali";
});

Task tsk2 = tsk1.ContinueWith((t) =>
{
    Console.WriteLine("tsk2 ran when tsk1 threw an exception");
}, TaskContinuationOptions.OnlyOnFaulted);

tsk2.Wait();

```

No exemplo acima, o segundo parâmetro do método tsk1.ContinueWith (TaskContinuationOptions) foi especificado com OnlyOnFaulted, que diz que o tsk2 só pode ser executado se o tsk1 lançou uma exceção sem tratamento, caso contrário, ignorará a execução do tsk2.

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/exception.png" alt="Image" width="100%" />
</p>
 
Da mesma forma, podemos especificar TaskContinuationOptions com outras enumerações, ou seja, OnlyOnCanceled, NotOnFaulted, etc. A tarefa retornada não será agendada para execução até que a tarefa atual seja concluída. Se os critérios de continuação especificados por meio do parâmetro continuationOptions não forem atendidos, a tarefa de continuação será cancelada em vez de agendada. Dessa forma, você pode adicionar diferentes métodos de continuação que serão executados quando ocorrer uma exceção, a tarefa for cancelada ou a tarefa for concluída com êxito. O código abaixo mostra como fazer isso.

```csharp
Task<int> t = Task.Run(() =>
{
    return 42;
});

t.ContinueWith((i) =>
{
    Console.WriteLine("Canceled");
}, TaskContinuationOptions.OnlyOnCanceled);
t.ContinueWith((i) =>
{
    Console.WriteLine("Faulted");
}, TaskContinuationOptions.OnlyOnFaulted);

var completedTask = t.ContinueWith((i) =>
{
    Console.WriteLine("Completed");
}, TaskContinuationOptions.OnlyOnRanToCompletion);
```

### ASYNC AND AWAIT

Na maioria das linguagens imperativas, incluindo as versões atuais do Visual Basic e do C#, a execução dos métodos (ou das funções, ou dos procedimentos) é contínua, isso significa que elas permitem que você expresse a sua lógica de programação como uma sequência de etapas separadas a serem executadas uma após a outra. Ou seja, uma vez que uma thread de controle comece a executar um determinado método, ela ficará ocupada com essa tarefa até que a execução do método seja concluída. 

Às vezes, essa continuidade, esse sincronismo é um problema pois, não há nada que um método possa fazer para progredir,  tudo o que ele pode fazer é esperar que algo aconteça: um download, o acesso a um arquivo, o cálculo executado em uma thread diferente, etc. Nesses casos, a thread fica totalmente ocupada sem fazer nada. 

O termo geralmente usado nessas situações é: thread bloqueado; o método que causa isso é conhecido como bloqueador. Ao escrever programas de servidor, você não quer threads bloqueados. Você paga pelos threads bloqueados,esses threads poderiam servir a outras solicitações.

O comportamento síncrono pode deixar os usuários finais com uma má experiência e uma interface bloqueada/congelada sempre que o usuário tentar realizar alguma operação demorada. Nestes casos, uma abordagem assíncrona (threads) seria melhor. Uma chamada de método assíncrono (criação de uma thread) irá retornar imediatamente para que o programa possa realizar outras operações enquanto o método chamado conclui o seu trabalho em determinadas situações.

O comportamento do método assíncrono é diferente do síncrono, porque um método assíncrono é uma thread separada. Você cria a thread; a thread começa a executar, mas o controle é imediatamente retornado para a thread que a chamou, enquanto a outra thread continua a executar.Em geral, a programação assíncrona faz sentido em dois cenários:
1.	Se você estiver criando uma aplicação com uma interface intensiva na qual a experiência do usuário é a principal preocupação. Neste caso, uma chamada assíncrona permite que a interface do usuário continue a responder e não fique congelada; 
2.	Se você tem um trabalho computacional complexo(muitos cálculos) ou muito demorado a fazer, e você tem que continuar interagindo com a interface do usuário do aplicativo enquanto espera a resposta de volta a partir da tarefa de longa duração;

Portanto, executar uma tarefa vinculada à CPU é diferente de uma tarefa vinculada à E/S. As tarefas ligadas à CPU sempre usam algum thread para executar seu trabalho. Uma tarefa associada a E/S assíncrona não usa um thread até que a E/S seja concluída.

Se você estiver criando um aplicativo cliente que precise permanecer responsivo enquanto as operações em segundo plano estiverem em execução, poderá usar a palavra-chave await para descarregar uma operação de longa execução para outro thread. Embora isso não melhore o desempenho, melhora a capacidade de resposta. A palavra-chave await também garante que o restante do seu método seja executado no thread correto da interface do usuário para que você possa atualizar a interface do usuário.

Criar um aplicativo escalável que use menos threads é outra história. Melhorar a escala do código significa alterar a implementação real do código. O xódigo abaixo mostra um exemplo disso.

```csharp
public static string DebugInfo
{
    get
    {
        ThreadPool.GetMaxThreads(out var maxThreads, out _);
        ThreadPool.GetAvailableThreads(out var threads, out _);
        var usedThreads = maxThreads - threads;
        var mt = $"{usedThreads.ToString().PadLeft(4)}/{maxThreads.ToString().PadLeft(4)}";
        return $"Threads {mt.PadRight(8)}";
    }
}

public static Task SleepAsyncA(int millisecondsTimeout)
{
    return Task.Run(() => { Console.WriteLine("SleepAsyncA " + DebugInfo); Thread.Sleep(millisecondsTimeout); });
}

public static Task SleepAsyncB(int millisecondsTimeout)
{
    TaskCompletionSource<bool> tcs = null;
    var t = new Timer(delegate { tcs.TrySetResult(true); }, null, -1, -1);

    Console.WriteLine("SleepAsyncB " + DebugInfo);

    tcs = new TaskCompletionSource<bool>(t);
    t.Change(millisecondsTimeout, -1);

    return tcs.Task;
}
```

O método SleepAsyncA forçará um Thread do TPL ThreadPool a dormir pelo período de milissegundosTimeout, efetivamente tornando esse Thread inutilizável. É responsivo porque tem a aparência de assincronia mas não é escalável, porque vincula um recurso limitado (bloqueando um thread). O SleepAsyncB, usando um Timer, está atrasando um trecho de código para ser executado posteriormente até que milissegundosTimeout termine, em vez de bloquear uma thread. Isso não usa um thread, porque é uma funcionalidade nativa, fornecida pelo sistema operacional. O segundo método é responsivo e escalável, no entanto, enquanto SleepAsyncB é um bom exemplo de como usar construções de tarefas como TaskCompletionSource, ele pode ser substituído por uma única chamada para Task.Delay (millisecondsTimeout), como abaixo:

```csharp
public static Task SleepAsyncC(int millisecondsTimeout)
{
    Console.WriteLine("SleepAsyncC " + DebugInfo);
    return Task.Delay(millisecondsTimeout);
}
```

Por exemplo, em escala, se você tivesse 100.000 chamadas pendentes no SleepAsyncA; ou você esgotaria o Threadpool e eles iniciariam na fila ou você teria 100.000 threads ativos, nenhum dos quais é muito bom para escalabilidade.O SleepAsyncB, por outro lado, usaria 0 threads enquanto as 100.000 chamadas estavam aguardando e não fazer nada é infinitamente mais escalável do que fazer alguma coisa.

```csharp
var ms = 5000;
Console.WriteLine("Start " + DebugInfo);
var listA = Enumerable.Range(0, 10).Select(x => SleepAsyncA(ms));
Task.WaitAll(listA.ToArray());

var listB = Enumerable.Range(0, 10).Select(x => SleepAsyncB(ms));
Task.WaitAll(listB.ToArray());

var listC = Enumerable.Range(0, 10).Select(x => SleepAsyncC(ms));
Task.WaitAll(listC.ToArray());
```

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/chamadas.png" alt="Image" width="200px" />
</p>
 
Ao usar as palavras-chaves async and await, lembre-se disso. Apenas agrupar todas as operações em uma tarefa e aguardá-las não fará com que seu aplicativo tenha um desempenho melhor. No entanto, poderia melhorar a capacidade de resposta, o que é muito importante nos aplicativos clientes.

A partir da versão 5.0 da linguagem C# o modificador async/wait e Async e Await no Visual Basic, oferecem uma maneira completamente diferente e fácil de fazer programação assíncrona. Ao utilizar essas duas palavras-chave, você pode usar os recursos do. NET Framework ou o Windows Runtime para criar um método assíncrono quase tão facilmente como você cria um método síncrono. Antes do C# 5.0, era necessário fazer uso de um BackgroundWorker para executar o thread da interface do usuário.

O método é executado de forma síncrona até que ele alcance a primeira expressão await, e neste ponto o método é suspenso até que a tarefa seja completada. Se um método que esta sendo modificado por uma palavra-chave async não contém uma expressão ou uma instrução await, o método é executado de forma síncrona. Um aviso do compilador o avisa sobre qualquer método assíncrono que não contiver um await porque essa situação pode indicar um erro. 

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/asyncdothat.png" alt="Image" width="400px" />
</p>
 

```csharp
static async Task DoStuff()
{
    // If we comment out the await Task.Run instructions and
    // everything happens synchronously... 
    await Task.Run(() =>
    {
        var t = CountToFifty();
    });

    // This code will not run until the CountToFifty call has completed
    Console.WriteLine("Counting to 50 completed...");
}

private static async Task<string> CountToFifty()
{
    int counter;

    for (counter = 0; counter < 51; counter++)
        Console.WriteLine("BG thread: " + counter);

    return "Counter = " + counter;
}

DoStuff();

for (int i = 0; i < 100; i++)
    Console.WriteLine("Working on the Main Thread....");
 
```

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/tipoderetorno.png" alt="Image" width="500px" />
</p>
 

Um método async (assíncrono) pode ter um tipo de retorno Task, Task(Of TResult) ou void. O método não pode declarar qualquer parâmetro ref ou out, embora ele pode chamar métodos que tenham esses parâmetros.
1.	Você especifica ```Task<TResult>``` como o tipo de retorno de um método assíncrono se a declaração de retorno do método especifica um operando do tipo TResult. 
2.	Você usa Task se nenhum valor significativo é retornado quando o método for concluído.
3.	O tipo de retorno void é usado principalmente para definir manipuladores de eventos, onde um tipo de retorno void é necessário. 

Muitas das classes na .NET Framework Library que lidam com E/S foram modificadas adicionando a eles métodos assíncronos para dar suporte ao padrão async/await. Se você tem classes que lidam com E/S, você pode fazer o mesmo. Veja como você pode alterar um método síncrono existente para um método assíncrono. Aqui você tem o método ReadDataFromIO:

```csharp
public static double ReadDataFromIO()
{
    // We are simulating an I/O by putting the current thread to sleep. 
    Thread.Sleep(2000);
    return 10d;
}
```

A variante assíncrona do método pode ser implementada de maneira simples:

```csharp
public static Task<double> ReadDataFromIOAsync()
{
    return Task.Run(new Func<double>(ReadDataFromIO));
}
```

Para tornar um método assíncrono, você deve retornar uma Task ou ```Task<TResult>```  e adicionar o sufixo Async ao nome do método. O sufixo existe para que os programadores que usam sua biblioteca saibam que o método é o equivalente assíncrono do seu método síncrono.

Quando um método é marcado com um modificador assíncrono, ele pode ter um dos três tipos de retorno a seguir: void, Task e ```Task<TResult>```. Se seu método síncrono estava retornando void, você pode escolher entre void e Task. Se o método não for um manipulador de eventos (Controles de tela), a recomendação é retornar a Task. Ao retornar Task, você torna o método não apenas assíncrono, mas também awaitable. Se seu método síncrono estava retornando algo além de void, você deve alterar o tipo de retorno para ```Task<TResult>```. Como no exemplo acima, para que o método ReadDataFromIO retorne double o método variante assíncrona ReadDataFromIOAsync tem que ter como retorno ```Task<double>```

```csharp
lblResult.Content = await ReadDataFromIOAsync. 
```

Equivalente a:

```csharp
Task<double> task = ReadDataFromIOAsync();      
lblResult.Content = task.Result;
```

Em métodos assíncronos, você usa as palavras-chave e tipos para indicar o que você quer fazer, e o compilador faz o resto, incluindo manter o controle do que deve acontecer quando o controle retorna para um ponto await em um método suspenso. Existem algumas regras básicas que devem ser seguidas para o uso de async e await:
- A palavra-chave await não pode ser inserida em um dentro de uma instrução lock (que indica para uma aplicação que naquele momento alguma coisa será feita com o objeto que não pode ser interrompida);
- Com blocos try-catch-finally, await não deve ser utilizada nas seções catch ou finally;
- Métodos Async não podem usar parâmetros "ref" ou "out";
- Construtores de classe não podem ser marcados com async nem podem usar a palavra-chave await;
- Await só pode ser usado em métodos assinalados com async;
- Os assessores Property não podem ser marcados como async nem podem usar await;

A classe FileStream, por exemplo, expõe métodos assíncronos, como WriteAsync e ReadAsync. Eles usam uma implementação que utiliza E/S assíncrona real. Dessa forma, eles não usam um thread enquanto aguardam no disco rígido do seu sistema para ler ou gravar alguns dados.

Quando uma exceção ocorre em um método assíncrono, você normalmente espera uma AggregateException. No entanto, o código gerado ajuda a desembrulhar o AggregateException e lança a primeira de suas exceções internas. Isso torna o código mais intuitivo de usar e mais fácil de depurar.

Outra coisa importante ao trabalhar com código assíncrono é o conceito de um SynchronizationContext, que conecta seu modelo de aplicativo ao modelo de thread. Por exemplo, um aplicativo WPF usa um único thread da interface do usuário e potencialmente vários threads de segundo plano para melhorar a capacidade de resposta e distribuir o trabalho entre várias CPUs. Um aplicativo ASP.NET, no entanto, usa threads do pool de threads que são inicializados com os dados corretos, como usuário e cultura atuais, para atender a solicitações de entrada. O SynchronizationContext abstrai a maneira como esses diferentes aplicativos funcionam e garante que você acabe no thread certo quando precisar atualizar algo na interface do usuário ou processar uma solicitação da Web.

A palavra-chave await garante que o SynchronizationContext atual seja salvo e restaurado quando a tarefa terminar. Ao usar await dentro de um aplicativo WPF, isso significa que, após a conclusão da tarefa, seu programa continua sendo executado no thread da interface do usuário. Em um aplicativo ASP.NET, o código restante é executado em um thread que possui o conjunto de informações culturais, principais e outras informações do cliente.
O exemplo a seguir mostra um aplicativo Windows Forms que baixa um site e coloca o resultado em um Textbox e ConfigureAwait é falso (SynchronizationContext desativado).

```csharp
HttpClient httpClient = new HttpClient();
string content = await httpClient
    .GetStringAsync("http://www.microsoft.com")
    .ConfigureAwait(false);

////Funicona somente com ConfigureAwait(true), SynchronizationContext = true
textBox1.Text = content;
```
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/textboxcontent.png" alt="Image" width="100%" />
</p>

Este exemplo lança uma exceção denominada Cross Threading; a linha textBox1.Text não é executada no thread da interface do usuário devido ao ConfigureAwait(false). Em um ambiente multithread, apenas um thread da interface do usuário pode alterar o valor dos controles da interface do usuário (botão, rótulo, caixa de texto etc.). Se outro thread tentar alterar o valor de um controle de interface do usuário, uma exceção de thread cruzado surgirá porque o Runtime não permitirá que nenhum thread manipule diretamente outros dados de thread.

Para eliminar o erro, neste caso, somente altere para ConfigureAwait(true). Uma outra maneira para alterar os valores do controle da interface do usuário de outros threads é utilizando o método BeginInvoke. Faz isso de uma maneira thread-safe. Requer um delegado, que bloqueia (cria um lock) e informa qual controle da interface do usuário precisa alterar seu valor.


```csharp
Task task = Task.Run(() =>
{
    this.BeginInvoke(new Action(() =>
    {
        textBox1.Text = content;
    }));
});
```


Desabilitando o SynchronizationContext, seu código tem um desempenho melhor e há casos em que o seu código de continuação possa ser executado em qualquer thread, pois não precisa atualizar a interface do usuário após a conclusão, como ao gravar o conteúdo em um arquivo:


```csharp
HttpClient httpClient = new HttpClient();
string content = await httpClient
    .GetStringAsync("http://www.microsoft.com")
    .ConfigureAwait(false);

using (FileStream sourceStream = new FileStream("temp.html",
        FileMode.Create, FileAccess.Write, FileShare.None,
        4096, useAsync: true))
{
    byte[] encodedText = Encoding.Unicode.GetBytes(content);
    await sourceStream.WriteAsync(encodedText, 0, encodedText.Length)
    .ConfigureAwait(false);
};
```


A seguir temos um exemplo de código síncrono que acessa um banco de dados e preenche um controle TextBox em um formulário com dados. Esse código é totalmente síncrono. 


```csharp
private static void CarregaDados()
{
    StringBuilder txtDados = new StringBuilder();
    var connectionString = @"Data Source=localhost;Initial Catalog=Cadastro;Integrated Security=True";
    string sql = @"select Id,Nome from Alunos";
    using (SqlConnection conn = new SqlConnection(connectionString))
    {
        SqlCommand cmd = new SqlCommand(sql, conn);
        conn.Open();
        SqlDataReader rdr = cmd.ExecuteReader();
        while (rdr.Read())
        {
            txtDados.Append("\nId: ");
            txtDados.Append(rdr.GetValue(0) + "\t\t" + rdr.GetValue(1));
            txtDados.Append("\n");
        }

        Console.WriteLine(txtDados);
    }
}
```

Agora veja como ficou o código do exemplo usando async e await: Este código além de usar async e await também usa os métodos **OpenASync(), ExecuteReaderAsync(), ReadAsync() e ```GetFieldValueAsync<T>()```** da versão 4.5.

```csharp
private static async void CarregarDadosAssincrono()
{

    StringBuilder txtDados = new StringBuilder();
    var connectionString = @"Data Source=localhost;Initial Catalog=Cadastro;Integrated Security=True";
    string sql = @"select Id,Nome from Alunos";
    using (SqlConnection conn = new SqlConnection(connectionString))
    {
        SqlCommand cmd = new SqlCommand(sql, conn);
        await conn.OpenAsync();

        using (SqlDataReader rdr = await cmd.ExecuteReaderAsync())
        {
            while (await rdr.ReadAsync())
            {
                txtDados.Append("\nId: ");
                txtDados.Append(await rdr.GetFieldValueAsync<int>(0) + "\t\t" + await rdr.GetFieldValueAsync<string>(1));
                txtDados.Append("\n");
            }

            Console.WriteLine(txtDados);
        }
    }
}
```

É importante decidir antes de criar um SqlDataReader se você precisa usar o modo de acesso não-sequencial ou sequencial. Na maioria dos casos, utilizar o modo de acesso padrão (não-sequencial) é a melhor opção, pois permite um modelo de programação mais fácil (você pode acessar qualquer coluna em qualquer ordem), e você obterá um melhor desempenho usando ReadAsync. 

No entanto, desde que o modo de acesso não sequencial tem de armazenar os dados para toda a linha, ela pode causar problemas se você estiver lendo uma grande coluna do servidor (como varbinary (MAX), varchar (max), nvarchar (MAX) ou XML). Neste caso, usando o modo de acesso seqüencial lhe permitirá transmitir estas grandes colunas ao invés de ter que colocar a coluna inteira na memória.

É também uma boa ideia chamar ReadAsync no modo não-seqüencial isso vai ler todos os dados da coluna, o que pode abranger vários pacotes, permitindo o acesso mais rápido aos valores da coluna. A seguir uma breve descrição dos métodos usados:

|     Métodos                    |     Descrição                                                                                                                                                                                                                                                                                                                                                                                                                    |
|--------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     OpenASync()                |     Esta é a versão assíncrona do método Open. Os provedores devem ser   sobrescritos com uma implementação adequada. A implementação padrão invoca a   chamada Open síncrona e retorna uma tarefa concluída. Exceções geradas por   Open serão comunicadas através da propriedade Exception Task retornada. Não   invoque outros métodos e propriedades do objeto DbConnection até que a tarefa   retornada esteja completa.    |
|     ExecuteReaderAsync()       |     Inicia a execução assíncrona da instrução Transact-SQL ou   procedimento armazenado que é descrito por este SqlCommand.                                                                                                                                                                                                                                                                                                      |
|     ReadAsync()                |     Uma versão assíncrona de método Read, que avança o leitor para o   próximo registro em um conjunto de resultados. Este método chama ReadAsync   com CancellationToken.None.                                                                                                                                                                                                                                                  |
|     ```GetFieldValueAsync<T>()```    |     Obtém o valor especifica pela coluna do tipo de forma assíncrono.                                                                                                                                                                                                                                                                                                                                                            |

### PLINQ - Parallel Language Integrated Query

PLINQ é a versão paralela do LINQ. Você pode usá-lo em objetos para potencialmente transformar uma consulta seqüencial em paralela sobre todos os tipos de dados. Isso significa que as consultas podem ser executadas em vários threads, particionando a fonte de dados em threads. Cada threadé executado em threads de trabalho separados em paralelo em vários processadores. Os métodos de extensão para usar o PLINQ são definidos na classe System.Linq.ParallelEnumerable. Versões paralelas de operadores LINQ, como Where, Select, SelectMany, GroupBy, Join, OrderBy, Skip e Take, podem ser usadas. Os seguintes métodos comuns para ajudar no paralelismo:

|     Método             |     Descrição                                                          |
|------------------------|------------------------------------------------------------------------|
|     AsParallel()      |     Divide a fonte de dados em threads em vários   threads             |
|     AsSequential()    |     Especifique que a consulta deve ser executada   sequencialmente    |
|     AsOrdered()       |     Especifique que a consulta deve preservar a ordem   dos dados      |
|     AsUnordered()      |     a consulta não deve preservar a ordem dos dados                    |
|     ForAll()          |     Processa o resultado em paralelo                                   |

O tempo de execução determina se faz sentido transformar sua consulta em paralela. Ao fazer isso, ele gera objetos Task e começa a executá-los. Se você deseja forçar o PLINQ a uma consulta paralela, pode usar o método WithExecutionMode e especificar que ele sempre deve executar a consulta em paralelo.

Você também pode limitar a quantidade de paralelismo usada com o método WithDegreeOfParallelism. Você passa esse método para um número inteiro que representa o número de processadores que deseja usar. Normalmente, o PLINQ usa todos os processadores (até 64), mas você pode limitá-lo com este método, se desejar.
Uma coisa a ter em mente é que o processamento paralelo não garante nenhuma ordem específica. Os resultados variam dependendo da quantidade de CPUs disponíveis. Ao usar o PLINQ, você pode usar o operador ForAll para iterar sobre uma coleção, quando a iteração também pode ser feita de maneira paralela. Ao contrário do foreach, o ForAll não precisa de todos os resultados antes de iniciar a execução. Neste exemplo, o ForAll remove, no entanto, qualquer ordem de classificação especificada. O código a seguir mostra como isso funciona.

```csharp
var numbers = Enumerable.Range(0, 50);
var parallelResult = numbers.AsParallel().WithDegreeOfParallelism(10)
.Where(i => i % 2 == 0);

parallelResult.ForAll(e => Console.Write(e + ", "));
```
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/parallelresult.png" alt="Image" width="100%" />
</p>

Se você deseja garantir que os resultados sejam ordenados, você pode adicionar o operador AsOrdered. Sua consulta ainda é processada em paralelo, mas os resultados são armazenados em buffer e classificados. Se você possui uma consulta complexa que pode se beneficiar do processamento paralelo, mas também possui algumas partes que devem ser feitas sequencialmente, é possível usar o AsSequential para impedir que a consulta seja processada em paralelo. O exemplo abaixo mostra como você pode usar o operador AsSequential para garantir que o método Take retorne ordenada.

```csharp
var parallelOrdered = numbers.AsParallel().AsOrdered()
    .Where(i => i % 2 == 0).AsSequential();

foreach (int i in parallelResult.Take(5))
    Console.WriteLine(i);
```

Obviamente, pode acontecer que algumas das operações em sua consulta paralela gerem uma exceção. O .NET Framework lida com isso agregando todas as exceções em um AggregateException. Esta exceção expõe uma lista de todas as exceções que ocorreram durante a execução paralela. O exemplo abaixo mostra como você pode lidar com isso.

```csharp
public static bool IsEven(int i)
{
    if (i % 10 == 0) throw new ArgumentException("i");
    return i % 2 == 0;
}

var numbers = Enumerable.Range(0, 20);
try
{
    var parallelResult = numbers.AsParallel()
    .Where(i => IsEven(i));
    parallelResult.ForAll(e => Console.WriteLine(e));
}
catch (AggregateException e)
{
    Console.WriteLine("There where {0} exceptions", e.InnerExceptions.Count);
}
```

Como você pode ver, duas exceções foram lançadas durante o processamento dos dados. Você pode inspecionar essas exceções percorrendo a propriedade InnerExceptions.

### CONCURRENT COLLECTIONS

Em C#, temos as coleções definidas em System.Collections e System.Collections.Generic. As coleções genéricas são de tipo seguro, o que significa que, em tempo de compilação, podemos fazer uma coleção de qualquer tipo. Mas essas coleções não são seguras para threads. Antes do .NET 4, se você precisava de uma coleção segura para threads, precisava implementá-la por conta própria. Eles se tornam vulneráveis quando vários threads podem manipular os mesmos dados ao mesmo tempo. Ao trabalhar em um ambiente multithread, você precisa garantir que não está manipulando dados compartilhados ao mesmo tempo sem sincronizar o acesso. Em um ambiente multithread, vários threads podem acessar os mesmos dados ao mesmo tempo para ler/adicionar/editar. Esses dados não são seguros para threads e se tornam vulneráveis a vários threads.

O .NET Framework oferece algumas classes de coleção criadas especificamente para uso em ambientes simultâneos, que é o que você tem quando usa multithreading. Essas coleções são seguras para threads, o que significa que elas usam internamente a sincronização para garantir que possam ser acessadas por vários threads ao mesmo tempo. Coleções genéricas também podem se tornar seguras para threads se forem usadas em uma instrução de bloqueio adequada, mas bloquear a coleção inteira para adicionar/remover um item pode ser um grande problema de desempenho. 

As Concurrent Collections definidas no namespace System.Collections.Concurrent, são as seguintes:
- **```ConcurrentDictionary<TKey, T>```**: dicionário seguro de thread em pares de valores-chave
- **```BlockingCollection<T>```**: fornece um padrão de consumidor de produtor clássico. Implementa a interface IProducerConsumerCollection<T>, fornecendo recursos de bloqueio e delimitação. 
- **```ConcurrentBag<T>```**: implementação segura de thread de uma coleção não ordenada, possui o método Add() para adicionar um item e o método TryTake() para remover e retornar o item
- **```ConcurrentQueue<T>```**: estrutura de dados FIFO segura para thread, possui o método Enque() para enfileirar um item e o método TryDeque() para remover e retornar o primeiro item.
- **```ConcurrentStack<T>```**: estrutura de dados LIFO segura para threads, possui o método Push() para enviar um item e o método TryPop() para remover e retornar o último item.

Da lista acima, o ConcurrentDictionary pode ser usado como uma coleção de uso geral, enquanto outros são usados principalmente em cenários produtor-consumidor (ou seja, threads dedicados para adicionar e excluir).

### ```ConcurrentDictionary<TKey, T>```

Um ConcurrentDictionary armazena pares de chave e valor de maneira segura para threads. Você pode usar métodos para adicionar e remover itens e atualizar itens no local, se existirem. Ao trabalhar com um ConcurrentDictionary, você tem métodos que podem adicionar, obter e atualizar itens atomicamente. Uma operação atômica significa que será iniciada e finalizada como uma única etapa sem que outros threads interfiram. A tabela abaixo mostra os métodos que você pode usar em um ConcurrentDictionary.

|     Método         |     Descrição                                                                                                         |
|--------------------|-----------------------------------------------------------------------------------------------------------------------|
|     TryAdd         |     Se outro thread tentar adicionar um novo valor de chave que já foi adicionado por outro thread, ele   ignora a iteração e move o controle para a próxima iteração.    |
|     TryUpdate      |     Verifica se o valor atual é igual ao valor existente antes de   atualizá-lo.                                                                                             |
|     AddOrUpdate    |     garante que um item seja adicionado se não estiver lá e atualizado   para um novo valor, se estiver.                                                                     |
|     GetOrAdd       |     obtém o valor atual de um item, se estiver disponível; caso   contrário, ele adiciona o novo valor usando um método de fábrica.                                          |


```csharp
var dict = new ConcurrentDictionary<string, int>();
if (dict.TryAdd("k1", 42)) Console.WriteLine("Added");

if (dict.TryUpdate("k1", 21, 42)) Console.WriteLine("42 updated to 21");

dict["k1"] = 42; // Overwrite unconditionally
int r1 = dict.AddOrUpdate("k1", 3, (s, i) => i * 2);
int r2 = dict.GetOrAdd("k2", 3);
```

Por exemplo, ao usar uma coleção genérica em vários threads, Tsk1 e Tsk2 tentaram manipular a chave do dicionário; portanto, ocorre um erro.

```csharp
Dictionary<int, int> dic = new Dictionary<int, int>();
Task tsk1 = Task.Run(() =>
{
    for (int i = 0; i < 100; i++)
        dic.Add(i, i + 1);
});
Task tsk2 = Task.Run(() =>
{
    for (int i = 0; i < 100; i++)
        dic.Add(i + 1, i);
});
Task[] allTasks = { tsk1, tsk2 };
Task.WaitAll(allTasks); // Wait for all tasks
```

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/concurrentdictionary.png" alt="Image" width="100%" />
</p>


Já com ```ConcurrentDictionary<K, V>``` que é uma coleção segura para threads; no snippet de código abaixo, ele impede que vários threads funcionem no mesmo valor de chave. Dessa forma, nenhum conflito ocorre e, portanto, o programa é executado com êxito.

```csharp
ConcurrentDictionary<int, int> dic = new ConcurrentDictionary<int, int>();
Task tsk1 = Task.Run(() =>
{
    for (int i = 0; i < 100; i++)
        dic.TryAdd(i, i + 1);
});
Task tsk2 = Task.Run(() =>
{
    for (int i = 0; i < 100; i++)
        dic.TryAdd(i + 1, i);
});
Task[] allTasks = { tsk1, tsk2 };
Task.WaitAll(allTasks); // Wait for all tasks

foreach (var item in dic)
{
    Console.WriteLine($"Key: {item.Key},Value: {item.Value}");
}
Console.WriteLine("Program ran succussfully");
```

### ```### BlockingCollection<T>```

Esta coleção é segura para threads para adicionar e remover dados. A remoção de um item da coleção pode ser bloqueada até que os dados estejam disponíveis. A adição de dados é rápida, mas você pode definir um limite máximo. Se esse limite for atingido, a adição de um item bloqueará o thread de chamada até que haja espaço. BlockingCollection é, na realidade, um invólucro em torno de outros tipos de coleção. Se você não fornecer instruções específicas, ele usará o ConcurrentQueue por padrão.

Uma coleção regular explode ao ser usada em um cenário multithread porque um item pode ser removido por um thread enquanto o outro thread está tentando lê-lo. O código abaixo mostra um exemplo de uso de um BlockingCollection. Uma tarefa ouve novos itens sendo adicionados à coleção. Ele bloqueia se não houver itens disponíveis. A outra tarefa adiciona itens à coleção.


```csharp
BlockingCollection<string> col = new BlockingCollection<string>();
Task read = Task.Run(() =>
{
    while (true)
    {
//Se comentar essa linha imprimira infinitamente o "oi"
        Console.WriteLine(col.Take());

    }
});
Task write = Task.Run(() =>
{
    while (true)
    {
        string s = Console.ReadLine();
        if (string.IsNullOrWhiteSpace(s)) break;
        col.Add(s);
    }
});
write.Wait();
```


O programa termina quando o usuário não insere dados. Até isso, todas as strings inseridas são adicionadas pela Task write e removidas pela Task read. Você pode usar o método CompleteAdding para sinalizar para o BlockingCollection que nenhum outro item será adicionado. Se outros threads aguardarem novos itens, eles não serão mais bloqueados. A seguir outro exemplo onde limita-se o tamanho máximo para 10 itens e utiliza o CompleteAdding para finalizaro processo:


```csharp
Console.WriteLine("BlockingCollection Com Limite");
// A blocking collection that can hold no more than 10 items at a time.
var numberCollection = new BlockingCollection<string>(10);

Task read_lim = Task.Run(() =>
{
    while (!numberCollection.IsCompleted)
    {
        Console.WriteLine("Read " + numberCollection.Take());
    }
    Console.WriteLine("\r\nNo more items to take.");
});


// A simple blocking producer with no cancellation.
Task write_lim = Task.Run(() =>
{
    foreach (int i in Enumerable.Range(1, 10))
    {
        Console.WriteLine("adding " + i);
        numberCollection.Add(i.ToString());
    }

    numberCollection.CompleteAdding();
});

write_lim.Wait();
read_lim.Wait();
Console.WriteLine("FIM BlockingCollection Com Limite");
```

Você pode até remover as instruções while (true) do Task read, usando o método GetConsumingEnumerable, você obtém um IEnumerable que bloqueia até encontrar um novo item. Dessa forma, você pode usar um foreach com seu BlockingCollection para enumerá-lo e não precisa usar mais o método Take().


```csharp
BlockingCollection<string> col = new BlockingCollection<string>();

Task read = Task.Run(() =>
{
    foreach (string v in col.GetConsumingEnumerable())
        Console.WriteLine(v);
});
```


### ```ConcurrentBag<T>``` 

Um ConcurrentBag é apenas um saco de itens. Permite duplicatas e não possui uma ordem específica. Os métodos importantes são Add, TryTake e TryPeek.

```csharp
ConcurrentBag<int> bag = new ConcurrentBag<int>();
bag.Add(42);
bag.Add(21);
int result;
if (bag.TryTake(out result))
    Console.WriteLine("TryTake: " + result);
if (bag.TryPeek(out result))
    Console.WriteLine("There is a next item: {0}", result);
```


Um aspecto a ter em mente é que o método TryPeek não é muito útil em um ambiente multithread. Pode ser que outro thread remova o item antes que você possa acessá-lo. ConcurrentBag também implementa IEnumerable <T>, para que você possa iterar sobre ele. Essa operação é tornada segura para threads, fazendo um instantâneo da coleção quando você começa a iterá-la, para que os itens adicionados à coleção depois que você começou a iterá-la não fiquem visíveis. O exemplo abaixo mostra isso na prática.

```csharp
ConcurrentBag<int> bag2 = new ConcurrentBag<int>();
Task.Run(() =>
{
    bag2.Add(42);
    Thread.Sleep(1000); // Se comentar aqui, aparece 0 21 e 42
    bag2.Add(21);
});
Task.Run(() =>
{
    foreach (int i in bag2)
        Console.WriteLine(i);
}).Wait();

```

Esse código exibe apenas 42 porque o outro valor é adicionado após o início da iteração sobre a bolsa.

### ```ConcurrentQueue<T>```

Uma fila é uma coleção FIFO (primeiro a entrar, primeiro a sair). ConcurrentQueue oferece os métodos Enqueue e TryDequeue para adicionar e remover itens da coleção. Ele também possui um método TryPeek e implementa IEnumerable criando um instantâneo dos dados. A código abaixo mostra como usar um ConcurrentQueue.

```csharp
ConcurrentQueue<int> queue = new ConcurrentQueue<int>();
queue.Enqueue(42);
int result;
if (queue.TryDequeue(out result))
    Console.WriteLine("Dequeued: {0}", result);
```

O exemplo a seguir cria uma fila contendo todos os números inteiros entre um e um milhão. Duas tarefas paralelas são iniciadas, cada uma executando um while somando os valores até a fila se esgotar; nesse momento. Cada iteração do loop remove da fila um valor e o adiciona a um total. No entanto, ao final, uma exceção é lançada.

```csharp
IEnumerable<int> numbers = Enumerable.Range(1, 1000000);
Queue<int> _queued = new Queue<int>(numbers);
long _total = 0;

Task task1 = Task.Run(() =>
{
    while (true)
    {
        Interlocked.Add(ref _total, _queued.Dequeue());
    }
});

Task task2 = Task.Run(() =>
{
    while (true)
    {
        Interlocked.Add(ref _total, _queued.Dequeue());
    }
});

Task.WaitAll(task1, task2);

Console.WriteLine("Total: {0}", _total);
```
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/interlocked.png" alt="Image" width="100%" />
</p>


Vamos reescrever o exemplo anterior para usar uma fila simultânea. Isso requer apenas algumas modificações. Primeiro, precisamos alterar o tipo do objeto da fila. Em seguida, precisamos usar o TryDequeue em vez do Dequeue e adicionar o valor do parâmetro de saída ao total. Não precisamos mais esperar que uma exceção seja lançada para saber que esgotamos a fila. Em vez disso, podemos usar o valor de retorno do TryDequeue, interrompendo o loop quando o método retornar false.

```csharp
IEnumerable<int> numbers = Enumerable.Range(1, 1000000);
ConcurrentQueue<int> _queued = new ConcurrentQueue<int>(numbers);
long  _total = 0;

int value;
Task task1 = Task.Run(() =>
{
    while (_queued.TryDequeue(out value))
    {
        Interlocked.Add(ref _total, value);
    }
});

Task task2 = Task.Run(() =>
{
    while (_queued.TryDequeue(out value))
    {
        Interlocked.Add(ref _total, value);
    }
});

Task.WaitAll(task1, task2);

Console.WriteLine("Total: {0}", _total); //Total: 500000288629
```

O código atualizado é mostrado abaixo. No final do programa, o total é emitido para o console. Você deve ver um total de 500.000.500.000. No entanto, se você estiver usando um computador com mais de um núcleo de processador, provavelmente verá um resultado diferente.

A seguir iremos avaliar prós e contras de diferentes abordagens, começaremos com a Queue básica e avançaremos para uma solução final com ConcurrentQueue. 

### Fila regular com thread único

No exemplo abaixo, a fila genérica é usada para armazenar informações do pedido. Além disso, o método GetOrders é chamado na maneira de sincronização regular.

```csharp
private static void GetOrders(string custName, Queue<string> phoneOrders)
{
    for (int i = 0; i < 3; i++)
    {
        Thread.Sleep(100);
        string order = string.Format("{0} needs {1} phones", custName, i + 5);
        phoneOrders.Enqueue(order);
    }
}

var phoneOrders = new Queue<string>();
GetOrders("Prakash", phoneOrders);
GetOrders("Aradhana", phoneOrders);

foreach (var order in phoneOrders)
{
    Console.WriteLine("Phone Order: {0}", order);
}
```


Como o método GetOrders é chamado em sincronia ou um após o outro, a saída também é impressa de maneira semelhante (ou seja, primeiro Prakash e depois Aradhana).
 

### Fila regular com mais de um thread

Agora, vamos fazer a pequena alteração no código anterior, tornando-o assíncrono. Para isso, usamos uma tarefa que chamará GetOrders por dois threads diferentes.

```csharp
var phoneOrders = new Queue<string>();
Task t1 = Task.Run(() => GetOrders("Prakash", phoneOrders));
Task t2 = Task.Run(() => GetOrders("Aradhana", phoneOrders));
Task.WaitAll(t1, t2);

foreach (var order in phoneOrders)
{
    Console.WriteLine("Phone Order: {0}", order);
}
```


Ocorre uma exceção porque o método Enqueue da Fila não foi projetado para funcionar com mais de um thread paralelamente.O Multi-threading com a fila regular é imprevisível. Pode funcionar em alguns casos, mas se você tentar várias vezes, provavelmente receberá uma exceção, como acima.
 
 

### Fila regular com bloqueio manual e mais de um thread

A solução é ter algum tipo de sincronização de threads, manualmente ou fora da caixa. A seguir, vamos ver a maneira manual com uso da palavra-chave de lock. 

```csharp
static object lockObj = new object();
private static void GetOrdersWithLock(string custName, Queue<string> phoneOrders)
{
    for (int i = 0; i < 3; i++)
    {
        Thread.Sleep(100);
        string order = string.Format("{0} needs {1} phones", custName, i + 5);
        lock (lockObj)
        {
            phoneOrders.Enqueue(order);
        }
    }
}

var phoneOrders = new Queue<string>();
Task t1 = Task.Run(() => GetOrdersWithLock("Prakash", phoneOrders));
Task t2 = Task.Run(() => GetOrdersWithLock("Aradhana", phoneOrders));
Task.WaitAll(t1, t2);

foreach (var order in phoneOrders)
{
    Console.WriteLine("Phone Order: {0}", order);
}
```


Portanto, não há exceção neste momento, depois de colocar o bloqueio no método Enqueue Mas e se o Enqueue for chamado várias vezes, você teria que usar a instrução lock em várias partes.

### ConcurrentQueue com mais de um thread

Como você pode ver, para gerenciar a simultaneidade, não precisamos mais de bloqueio manual. É mais útil em situações em que, em um ambiente multithread, estamos lidando com métodos de fila em vários locais; e, colocar o bloqueio manual em todo lugar pode tornando um código impossível de manter.

```csharp
private static void GetOrders(string custName, object phoneOrders)
{
    for (int i = 0; i < 3; i++)
    {
        Thread.Sleep(100);
        string order = string.Format("{0} needs {1} phones", custName, i + 5);

        if (phoneOrders is ConcurrentQueue<string>)
            (phoneOrders as ConcurrentQueue<string>).Enqueue(order);
        else if (phoneOrders is Queue<string>)
            (phoneOrders as Queue<string>).Enqueue(order);
    }
}

var phoneOrders = new ConcurrentQueue<string>();
Task t1 = Task.Run(() => GetOrders("Prakash", phoneOrders));
Task t2 = Task.Run(() => GetOrders("Aradhana", phoneOrders));
Task.WaitAll(t1, t2);

foreach (var order in phoneOrders)
{
    Console.WriteLine("Phone Order: {0}", order);
}
```


Os métodos mais usados do ConcurrentQueue são:
- TryPeek: que buscará o elemento desde o início da fila sem removê-lo
- TryDequeue: que remove o elemento do início da fila, 

Eles definem o elemento excluído na variável out e retorna true, caso contrário, retorna false. Vamos dar uma olhada no código e como usá-lo.

```csharp
Console.WriteLine("Total orders before Dequeue/TryPeek are: {0}", phoneOrders.Count);
                
string myOrder;
if (phoneOrders.TryPeek(out myOrder))    //TryPeek  
    Console.WriteLine("Order \"{0}\" has been retrieved", myOrder);

//TryDequeue, Deletes the item from beginning of queue.  
if (phoneOrders.TryDequeue(out myOrder)) 
    Console.WriteLine("Order \"{0}\" has been removed", myOrder);
else
    Console.WriteLine("Order queue is empty", myOrder);

Console.WriteLine("Total orders after Dequeue/TryPeek are: {0}", phoneOrders.Count);

 
```


### ```ConcurrentStack<T>```

As implementações de ConcurrentStack são similares ao do ConcurrentQueue, com a diferença que  a coleção ConcurrentStack é uma pilha LIFO (último a entrar, primeiro a sair). O ConcurrentStack possui dois métodos importantes: Push e TryPop. Push é usado para adicionar um item à pilha; O TryPop tenta obter um item da pilha. Você nunca pode ter certeza se há itens na pilha porque vários threads podem estar acessando sua coleção ao mesmo tempo. Você também pode adicionar e remover vários itens de uma vez usando PushRange e TryPopRange. Quando você enumera a coleção, é tirado um instantâneo. O exemplo a seguir mostra como esses métodos funcionam.

```csharp
ConcurrentStack<int> stack = new ConcurrentStack<int>();
stack.Push(42);
int result;
if (stack.TryPop(out result))
    Console.WriteLine("Popped: {0}", result);
stack.PushRange(new int[] { 1, 2, 3 });
int[] values = new int[2];
stack.TryPopRange(values);
foreach (int i in values)
    Console.WriteLine(i);
```


Uma impementação semelhante da ConcurrentQueue<T> que vimos em exemplo anterior. Primeiro, uma pilha é inicializada e preenchida com todos os valores inteiros entre um e um milhão. Todo valor é então retirado da pilha e somado. O processo continua até que uma exceção seja lançada quando a pilha estiver esgotada. Devemos esperar que o total final seja de 500.000.500.000. No entanto, estamos usando duas tarefas paralelas para processar a pilha e a pilha básica <T> não é segura para threads. Isso leva a condições de corrida e a um resultado incorreto ao usar um computador com mais de um núcleo de processador.

```csharp
IEnumerable<int> numbers = Enumerable.Range(1, 1000000);
Stack<int> _stack = new Stack<int>(numbers);

long _total = 0;

int value;
Task task1 = Task.Run(() =>
{
    while (true)
    {
        Interlocked.Add(ref _total, _stack.Pop());
    }
});

Task task2 = Task.Run(() =>
{
    while (true)
    {
        Interlocked.Add(ref _total, _stack.Pop());
    }
});

Task.WaitAll(task1, task2);

Console.WriteLine("Total: {0}", _total);
```

 
Como no exemplo do artigo ConcurrentQueue <T>, você pode resolver esse problema com a instrução lock. No entanto, a classe ConcurrentStack <T> torna muito mais simples.

```csharp
IEnumerable<int> numbers = Enumerable.Range(1, 1000000);
ConcurrentQueue<int> _queued = new ConcurrentQueue<int>(numbers);
long _total = 0;

int value;
Task task1 = Task.Run(() =>
{
    while (_queued.TryDequeue(out value))
    {
        Interlocked.Add(ref _total, value);
    }
});

Task task2 = Task.Run(() =>
{
    while (_queued.TryDequeue(out value))
    {
        Interlocked.Add(ref _total, value);
    }
});

Task.WaitAll(task1, task2);

Console.WriteLine("Total: {0}", _total); // Total: 499933914565
```


### ```Interface  IProducerConsumerCollection<T>```

Define métodos para manipular coleções thread-safe destinadas ao uso de produtor/consumidor. Essa interface fornece uma representação unificada de coleções de produtor/consumidor para que abstrações de níveis mais altos, como o BlockingCollection<T>, possam usar a coleção como o mecanismo de armazenamento subjacente.

Com exceção da classe ConcurrentDictionary, todas as classes de coleção simultânea implantadas pela Microsoft implementam a interface IProducerConsumerCollection. Essa interface requer uma classe que a implemente para fornecer os métodos abaixo:
|     Método     |     Descrição                                  |
|----------------|------------------------------------------------|
|     CopyTo     |     Copia os elementos do objeto   IProducerConsumerCollection em uma matriz, iniciando no local especificado.    |
|     ToArray    |     Retorna uma nova matriz que contém todos os   elementos no IProducerConsumerCollection.     |
|     TryAdd     |     Tenta adicionar um objeto ao   IProducerConsumerCollection.          |
|     TryTake    |     Tenta remover e retornar um objeto do   IProducerConsumerCollection.     |

O exemplo a seguir mostra uma estrutura de dados de pilha que implementa a interface: 

```csharp
public class SafeStack<T> : IProducerConsumerCollection<T>
{
    // Used for enforcing thread-safety
    private object m_lockObject = new object();

    // We'll use a regular old Stack for our core operations
    private Stack<T> m_sequentialStack = null;

    #region Support for ICollection
    public int Count { get { return m_sequentialStack.Count; } }
    public object SyncRoot { get { return m_lockObject; } }
    public bool IsSynchronized { get { return true; } }
    #endregion

    #region Constructors
    public SafeStack()
    {
        m_sequentialStack = new Stack<T>();
    }

    public SafeStack(IEnumerable<T> collection)
    {
        m_sequentialStack = new Stack<T>(collection);
    }
    #endregion 

    #region IProducerConsumerCollection(T) 
    public void CopyTo(T[] array, int index)
    {
        lock (m_lockObject) m_sequentialStack.CopyTo(array, index);
    }

    public void CopyTo(Array array, int index)
    {
        lock (m_lockObject) ((ICollection)m_sequentialStack).CopyTo(array, index);
    }
    public T[] ToArray()
    {
        T[] rval = null;
        lock (m_lockObject) rval = m_sequentialStack.ToArray();
        return rval;
    }
    public bool TryAdd(T item)
    {
        Push(item);
        return true; // Push doesn't fail
    }
    public bool TryTake(out T item)
    {
        return TryPop(out item);
    }

    // Safe Push/Pop support
    public void Push(T item)
    {
        lock (m_lockObject) m_sequentialStack.Push(item);
    }

    public bool TryPop(out T item)
    {
        bool rval = true;
        lock (m_lockObject)
        {
            if (m_sequentialStack.Count == 0) { item = default(T); rval = false; }
            else
            {
                item = m_sequentialStack.Pop();
            }
        }
        return rval;
    }
    #endregion

    #region IEnumerable
    // Support for IEnumerable
    IEnumerator IEnumerable.GetEnumerator()
    {
        return ((IEnumerable<T>)this).GetEnumerator();
    }
    // Support for IEnumerable(T)
    public IEnumerator<T> GetEnumerator()
    {
        // The performance here will be unfortunate for large stacks,
        // but thread-safety is effectively implemented.
        Stack<T> stackCopy = null;
        lock (m_lockObject) stackCopy = new Stack<T>(m_sequentialStack);
        return stackCopy.GetEnumerator();
    }
    #endregion
}

SafeStack<int> stack = new SafeStack<int>();
IProducerConsumerCollection<int> ipcc = (IProducerConsumerCollection<int>)stack;

// Test Push()/TryAdd()
stack.Push(10); Console.WriteLine("Pushed 10");
ipcc.TryAdd(20); Console.WriteLine("IPCC.TryAdded 20");
stack.Push(15); Console.WriteLine("Pushed 15");
```


## Gerenciar multithreading 
- **Sincronizar recursos; implementar bloqueio; cancelar uma tarefa de execução longa; implementar métodos thread-safe para manipular condições de corrida**

Embora o multithreading possa oferecer muitas vantagens, não é fácil escrever um aplicativo multithread. Podem ocorrer problemas quando threads diferentes acessam alguns dados compartilhados, tais como:
- Não é tão fácil de seguir e entender.
- Não é tão previsível; embora, você precise garantir o mesmo resultado.
- Não é tão fácil depurar, tornando mais difícil encontrar bugs.
- É mais difícil de testar.

Como afirmado anteriormente, um dos problemas mais comuns é chamado de condição de corrida. Isso acontece quando dois threads tentam atualizar os mesmos dados. O que deve acontecer quando ambos tentam mudar algo ao mesmo tempo? Para fazer isso funcionar com sucesso, é importante sincronizar recursos.

### SINCRONIZAÇÃO DE VARIÁVEIS NO MULTITHREADING

Em um ambiente multithreading, a mesma variável pode ser acessada por dois ou mais threads. Se a operação executada em uma variável compartilhada for atômica ou segura para threads, ela produzirá um resultado preciso. Se a operação não for atômica ou não for segura para threads, ela produzirá resultados imprecisos.

Na operação atômica, apenas um único thread de cada vez pode executar uma única instrução e produzir resultados precisos; enquanto, em uma operação não atômica, mais de um thread está acessando e manipulando o valor de uma variável compartilhada, o que produz um resultado impreciso (por exemplo, se um thread está lendo um valor e o outro thread ao mesmo tempo está editando isto).


```csharp
int num = 0;
int length = 500000;
//Run on separate thread of threadpool
Task tsk = Task.Run(() =>
{
    for (int i = 0; i < length; i++)
    {
        num = num + 1;
    }
});
//Run on Main Thread
for (int i = 0; i < length; i++)
{
    num = num - 1;
}
tsk.Wait();
Console.WriteLine(num); //-6674 OU o OU 655
```

O trecho de código acima fornece resultados imprecisos porque dois threads estão acessando e manipulando o valor de "num" ao mesmo tempo. A declaração "num = num + 1;" é realmente uma combinação de mais de uma declaração; primeiro ele lerá o valor atual de "num", depois adiciona ou subtrai 1 do seu valor atual e o atribuirá a "num".

Imagine se a Main thread leu o valor de num = 6, mas o outro thread leu o valor de num = 3. Quando a Main thread diminui o valor de "num", ela se torna 5. Mas o outro thread já leu o valor de num = 3; quando incrementado, o valor de num torna-se "4", o que é totalmente errado. Isso ocorre porque a operação não é atômica. Consiste em uma leitura e uma gravação que acontecem em momentos diferentes. É por isso que o acesso aos dados com os quais você trabalha precisa ser sincronizado, para que você possa prever com segurança como seus dados são afetados.

As construções de sincronização podem ser divididas em quatro categorias:
1.	**Métodos de bloqueio simples**
Eles aguardam a conclusão de outro thread ou o período de tempo decorrido. Os métodos são: 
     - **Thread.Sleep**
     - **Thread.Join**
     - **Task.Wait/WaitAll**
2.	**Construções de bloqueio (locks)**
Isso limita o número de threads que podem executar alguma atividade ou executar uma seção de código por vez. Construções de bloqueio exclusivas são as mais comuns - elas permitem apenas um thread de cada vez e permitem que os threads concorrentes acessem dados comuns sem interferir entre si. As construções de bloqueio exclusivas padrão são:
     - **Palavra-chave lock**
     - **Monitor (Enter/Exit)**
     - **Mutex**
     - **SpinLock**
As construções de bloqueio não-exclusivas são: 
     - **Semaphore/SemaphoreSlim (introduced in Framework 4.0)**
     - **ReaderWriterLockSlim**
3.	**Construções de sinalização**
Isso permite que um thread pause até receber uma notificação de outro thread, evitando a necessidade de pesquisas ineficientes. Existem dois dispositivos de sinalização comumente usados: 
     - **EventWaitHandle (AutoResetEvent, ManualResetEvent)**
     - **Monitor (métodos Wait/Pulse/PulseAll)** 
No Framework 4.0 apresenta as classes:
     - **CountdownEvent** 
     - **Barrier**
4.	**Construções de sincronização sem bloqueio**
Eles protegem o acesso a um campo comum, chamando as primitivas do processador. O CLR e o C# fornecem as seguintes construções sem bloqueio: 
     - **Thread.MemoryBarrier**
     - **Thread.VolatileRead**
     - **Thread.VolatileWrite**
     - **Palavra-chave Volatile**
     - **Interlock**

### Dead Lock

Em um ambiente multithread, quando ocorre um deadlock pode ocorrer; ele congela o aplicativo porque duas ou mais atividades aguardam a conclusão uma da outra, fazendo com que nenhum deles seja concluído.

```csharp
//used as lock objects
object thislockA = new object();
object thislockB = new object();

Task tsk1 = Task.Run(() =>
    {
        lock (thislockA)
        {
            Console.WriteLine("thislockA of tsk1");
            lock (thislockB)
            {
                Console.WriteLine("thislockB of tsk2");
                Thread.Sleep(100);
            }
        }
    });
Task tsk2 = Task.Run(() =>
{
    lock (thislockB)
    {
        Console.WriteLine("thislockB of tsk2");
        lock (thislockA)
        {
            Console.WriteLine("thislockA of tsk2");
            Thread.Sleep(100);
        }
    }
});
Task[] allTasks = { tsk1, tsk2 };
Task.WaitAll(allTasks); // Wait for all tasks
Console.WriteLine("Program executed succussfully");
```


Aqui está como o aplicativo ficou congelado.
1.	Tsk1 adquire o bloqueio "thislockA".
2.	Tsk2 adquire o bloqueio "thislockB".
3.	O Tsk1 tenta adquirir o bloqueio "thislockB", mas ele já está retido pelo Tsk2 e, portanto, o Tsk1 bloqueia até que "thislockB" seja liberado.
4.	Tsk2 tenta adquirir o bloqueio "thislockA", mas é mantido pelo Tsk1 e, portanto, o Tsk2 bloqueia até que "thislockA" seja liberado. Nesse ponto, os dois threads estão bloqueados e nunca serão ativados. Portanto, o aplicativo congelou.

Para impedir que um aplicativo congele, é importante usar uma declaração de lock com cuidado; caso contrário, você atirará no seu próprio pé.

Abaixo iremos examinar brevemente as maneiras comuns de lidar com variáveis de sincronização em um ambiente multithread.

### MÉTODOS DE BLOQUEIO SIMPLES

### Join and Sleep

Você pode esperar que outro thread termine chamando seu método Join. Por exemplo:


```csharp
static void Main(string[] args)
{
    Thread t = new Thread(Go);
    t.Start();
    t.Join();
    Console.WriteLine("Thread t has ended!");
}

static void Go()
{
    for (int i = 0; i < 1000; i++) Console.Write("y");
}
```


Isso imprime "y" 1.000 vezes, seguido de "O tópico t terminou!" imediatamente depois. Você pode incluir um tempo limite ao chamar Join, em milissegundos ou como TimeSpan. Em seguida, retorna true se o thread terminou ou false se o tempo limite expirou.


```csharp
Thread.Sleep pausa o thread atual por um período especificado:

Thread.Sleep(TimeSpan.FromHours(1));  // sleep for 1 hour
Thread.Sleep(500);                     // sleep for 500 milliseconds
```


Enquanto aguarda um Sleep ou Join, um thread é bloqueado e, portanto, não consome recursos da CPU.

Thread.Sleep (0) renuncia imediatamente ao intervalo de tempo atual do thread, entregando voluntariamente a CPU a outros threads. O novo método Thread.Yield() do Framework 4.0 faz a mesma coisa - exceto que ele renuncia somente aos threads em execução no mesmo processador.

O modo de Thread.Sleep(0) ou Thread.Yield() é ocasionalmente útil no código de produção para ajustes avançados de desempenho. Também é uma excelente ferramenta de diagnóstico para ajudar a descobrir problemas de segurança de threads: se inserir Thread.Yield() em qualquer lugar do seu código cria ou interrompe o programa, você quase certamente tem um erro.

### CONSTRUÇÕES DE BLOQUEIO

### Lock (objeto)

O Lock é uma palavra-chave em C#; impede que um thread execute o mesmo bloco de código que outro thread está executando. Esse bloco de código é chamado de código bloqueado. Portanto, se um thread tentar inserir um código bloqueado, ele aguardará até que o objeto seja liberado. A palavra-chave lock chama Enter no início do bloco e Exit no final do bloco. A melhor prática é usar a palavra-chave lock com um objeto particular ou com uma variável de objeto estático particular para proteger dados comuns a todas as instâncias.

Ao aplicar um Lock o compilador traduz em uma chamada para System.Thread.Monitor. O exemplo abaixo mostra o uso do operador de Lock para corrigir o exemplo anterior.


```csharp
int num = 0;
int length = 500000;
object _lock = new object();
//Run on separate thread of threadpool
Task tsk = Task.Run(() =>
{
    for (int i = 0; i < length; i++)
    {
        lock (_lock)
            num = num + 1;
    }
});
//Run on Main Thread
for (int i = 0; i < length; i++)
{
    lock (_lock)
        num = num - 1;
}
tsk.Wait();
Console.WriteLine(num); //0
```


**Onde:**
- lock (_lock){...}: Impede que outros threads manipulem a memória compartilhada, ou seja, "n". Quando o controle sai do bloco, a memória compartilhada se torna utilizável para qualquer thread.
- _lock: é a mesma variável usada em vários threads, notificando outros threads se alguém já o usou para bloquear um bloco de código.
- Portanto, a memória compartilhada se torna segura para threads e o programa fornece um resultado preciso

Após essa alteração, o programa sempre gera 0 porque o acesso à variável n agora está sincronizado. Não há como um thread alterar o valor enquanto o outro thread estiver trabalhando com ele. No entanto, também faz com que os threads sejam bloqueados enquanto eles aguardam um pelo outro. Isso pode causar problemas de desempenho e pode até levar a um impasse (deadlock).

### Monitor (métodos Enter/Exit)

A classe Monitor também garante que nenhum outro thread possa executar a mesma seção de código ou uma memória compartilhada até que seja executado pelo proprietário do bloqueio. Monitores são primitivas de sincronização usadas para sincronizar o acesso a objetos. Eles são implementados no .NET na classe System.Threading.Monitor. A classe Monitor é usada em conjunto com tipos de referência, não tipos de valor, para garantir que apenas um thread possa acessar esse objeto por vez. 

A razão para não se adotar objetos de valor é que eles são copiados (boxed) quando enviados como parâmetros. O resultado será que o bloqueio será adquirido em um objeto, mas quando você o liberar, estará em outro objeto. Na prática, isso gera um bloqueio completamente novo a cada vez, perdendo o mecanismo de bloqueio.  Assim, se você chama-se um Exit em um objeto que você nunca chamou Enter, o .NET lançaria uma exceção. Felizmente, o compilador ajuda a gerar um erro quando você acidentalmente usa um tipo de valor para a instrução lock.

A melhor prática para lidar com bloqueios é criando um objeto de referência que é privado para a classe e que será usado apenas para esse fim. Um objeto público pode ser usado por outros threads para adquirir um bloqueio sem que seu código saiba. Se você precisar lidar com código legado ou procurar amostras na Internet, poderá encontrar um código que esteja bloqueado utilzando o “this” como objeto de referência. O código fica assim:

```csharp
lock (this) { // Code updating some shared data}
```


Embora esse seja um snippet de código C# perfeitamente válido e, de fato, adquire e libera um bloqueio no objeto atual, esse código possui um erro latente que pode se manifestar a qualquer momento. Isso porque a  variável  “this” pode ser usada por outro código para criar um bloqueio, causando conflitos. Veja o seguinte trecho de código:

```csharp
public class LockThisBadSample
{
    public void OneMethod()
    {
        lock (this)
        {
            Console.WriteLine("thislock of OneMethod");
            Thread. (100);
        }
    }
}

public class UsingTheLockedObject
{
    public void AnotherMethod()
    {
        LockThisBadSample lockObject = new LockThisBadSample();
        {
            // Do something else } }}
        }
    }
}

```

Como você pode ver, AnotherMethod adquire um bloqueio no lockObject, que é essa referência dentro da chamada OneMethod. Como você não tem controle sobre todo o código que gostaria de adquirir bloqueios nos objetos, isso pode facilmente levar a conflitos. A lição aqui é evitar o lock (this), mesmo que você veja exemplos online usando esse tipo de programação, e o MSDN não é uma exceção.

Pelo mesmo motivo, você não deve bloquear uma string. Devido à internação de seqüências de caracteres (o processo no qual o compilador cria um objeto para várias seqüências de caracteres que possuem o mesmo conteúdo), você pode estar subitamente solicitando um bloqueio em um objeto usado em vários locais.

Em geral, evite bloquear um tipo público ou instâncias fora do controle do seu código. As construções comuns lock (this), lock (typeof (MyType)) e lock ("myLock") violam esta diretriz:
- lock (this) é um problema se a instância puder ser acessada publicamente.
- lock (typeof (MyType)) é um problema se o MyType estiver acessível ao público.
- lock (“myLock”) é um problema porque qualquer outro código no processo que use a mesma sequência compartilhará o mesmo bloqueio.

A classe expõe apenas métodos estáticos que tomam como primeiro parâmetro o objeto no qual você deseja bloquear. A qualquer momento, no máximo, um thread pode colocar um bloqueio (lock) em um objeto chamando o método estático Monitor.Enter. Se outro thread chamar o Monitor.Enter antes do primeiro thread chamado Monitor.Exit, esse segundo thread será bloqueado até o primeiro thread chamar Monitor.Exit. No .NET, todos os objetos têm um campo que contém uma referência ao thread que adquiriu um bloqueio no objeto, uma lista pronta com todos os threads que desejam adquirir o bloqueio e uma lista de espera com todos os threads aguardando o objeto obter uma notificação através dos métodos Pulse ou PulseAll. A classe expõe vários métodos estáticos, alguns dos quais estão listados na tabela abaixo

|     Método       |     Descrição                                        |
|------------------|------------------------------|
|     Enter        |     Adquire um bloqueio exclusivo em um objeto   especificado. Se o bloqueio já foi adquirido por outro thread, o thread atual   será colocado na fila de espera e bloqueará sua execução até que o thread que   possui o objeto libere o bloqueio.    |
|     Exit         |     Libera um bloqueio exclusivo no objeto   especificado.                                                                                                                                                                                             |
|     IsEntered    |     Retorna true se o thread atual mantém o bloqueio   no objeto especificado. Este método foi introduzido no .NET 4.5.                                                                                                                                |
|     TryEnter     |     Tenta adquirir um bloqueio exclusivo no objeto   especificado. Este método possui seis sobrecargas, permitindo que você   especifique um tempo limite também.                                                                                      |

A linguagem C # fornece uma instrução lock como um atalho para o Monitor. O exemplo anterior poderia ter sido usado o Monitor da seguinte forma:

```csharp
object _lock = new object();

for (int i = 0; i < length; i++)
{
    //lock the block of code
    Monitor.Enter(_lock);

    try
    {
        num = num + 1;
    }
    finally
    {
        //unlock the locked code
        Monitor.Exit(_lock);
    }
}
```

**Onde**:
- O método Monitor.Enter ou Monitor.TryEnter é usado para bloquear um bloco de código para outros threads e impedir a execução de outros threads.
- O método Monitor.Exit é usado para desbloquear o código bloqueado para outro thread e permitir que outros threads o executem.
- Ao utilizar o try/catch, você garante que, mesmo que o código gere uma exceção, o bloqueio ainda seja liberado, resolvendo prblemas de deadlock. 

### Mutex

As duas principais construções exclusivas de bloqueio são lock/Monitores e Mutex. Dos dois, a construção de lock/Monitores é mais rápida e mais conveniente, mas garantem a segurança apenas dos threads que é gerada por um aplicativo e não tem controle sobre os threads provenientes de fora de um aplicativo. O Mutex, no entanto, tem um nicho em que seu bloqueio pode abranger aplicativos em diferentes processos no computador. Em outras palavras, o Mutex pode ser de todo o computador e de todo o aplicativo. Adquirir e liberar um Mutex sem assistência leva alguns microssegundos - cerca de 50 vezes mais lento que um lock. 

Com uma classe Mutex, você chama o método WaitOne para bloquear e ReleaseMutex para desbloquear. Fechar ou descartar um Mutex o libera automaticamente. Assim como na instrução lock, um Mutex pode ser liberado apenas a partir do mesmo thread que o obteve. Um uso comum para um Mutex entre processos é garantir que apenas uma instância de um programa possa ser executada por vez. Aqui está como é feito:

```csharp
static Mutex m1 = new Mutex(true, "Questpond");

static void Main(string[] args)
{
    if (IsInstance() == true)
    {

        Console.WriteLine("New Instance created...");
    }
    else
    {

        Console.WriteLine("Instance already acquired...");
    }

    Console.ReadLine();
}

static bool IsInstance()
{
    if (m1.WaitOne(5000, false) == false)
        return false;
    else
        return true;
}
```


No código acima, criamos uma função booleana chamada "IsInstance", que verifica se alguma outra instância está em execução ou não, e que alcançamos o uso da função booleana "WaitOne" que bloqueia a atual unidade de thread que o manipulador recebe o sinal. Aqui em nossa demonstração, o WaitOne espera por 5 segundos para receber o sinal do cabo de espera, se nenhum sinal for recebido até 5 segundos, ele retornará automaticamente falso. Se for um novo thread, ele retornará automaticamente true. Para ver o cenário em tempo real, siga estas etapas.
1.	Crie o código fonte completo
2.	Ir paraa  pasta BIN do aplicativo 
3.	Clique no exe e crie threads externos.
4.	Não feche o exe anterior e abra mais 2 ou 3 exe.

A primeira linha de comando aberta exibirá a mensagem como: Nova instância criada Todas as outras linhas de comando abertas exibirão mensagens como: Instância já adquirida

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.mutex/MCSDcert.png" alt="Image" width="350px" />
</p>



### Estrutura SpinLock

A estrutura System.Threading.SpinLock, como Monitor, concede acesso exclusivo a um recurso compartilhado com base na disponibilidade de um bloqueio. Quando SpinLock tenta adquirir um bloqueio que não está disponível, ele aguarda em um loop, verificando repetidamente até o bloqueio ficar disponível.

Usar um SpinLock é como usar um lock/Monitor comum, exceto:
- Spinlocks são estruturas.
- Spinlocks não são reentrantes, o que significa que você não pode chamar Enter no mesmo SpinLock duas vezes seguidas no mesmo thread. Se você violar essa regra, ela lançará uma exceção (se o rastreamento do proprietário estiver ativado) ou um deadlock (se o rastreamento do proprietário estiver desativado). Você pode especificar se deseja ativar o rastreamento do proprietário ao construir o SpinLock. O rastreamento do proprietário gera um impacto no desempenho.
- O SpinLock permite que você pergunte se o bloqueio foi realizado, através das propriedades IsHeld e, se o rastreamento do proprietário estiver ativado, IsHeldByCurrentThread.

Outra diferença é que, quando você chama Enter, deve seguir o padrão robusto de fornecer um argumento gotLock (que quase sempre é feito dentro de um bloco try/finally). Aqui está um exemplo:

```csharp
SpinLock sl = new SpinLock();

StringBuilder sb = new StringBuilder();

// Action taken by each parallel job.
// Append to the StringBuilder 10000 times, protecting
// access to sb with a SpinLock.
Action action = () =>
{
    bool gotLock = false;
    for (int i = 0; i < 10000; i++)
    {
        gotLock = false;
        try
        {
            sl.Enter(ref gotLock);
            sb.Append((i % 10).ToString());
        }
        finally
        {
            // Only give up the lock if you actually acquired it
            if (gotLock) sl.Exit();
        }
    }
};

// Invoke 3 concurrent instances of the action above
Parallel.Invoke(action, action, action);

// Check/Show the results
Console.WriteLine("sb.Length = {0} (should be 30000)", sb.Length);
Console.WriteLine("number of occurrences of '5' in sb: {0} (should be 3000)",
    sb.ToString().Where(c => (c == '5')).Count());
```


Assim como ocorre com um bloqueio comum, o gotLock será falso após chamar Enter se (e somente se) o método Enter lançar uma exceção e o bloqueio não tiver sido realizado. Isso acontece em cenários muito raros (como Abort ser chamado no thread ou saída de OutOfMemoryException) e permite saber com segurança se deve chamar Exit posteriormente. O SpinLock também fornece um método TryEnter que aceita um tempo limite.

Um SpinLock faz mais sentido ao escrever suas próprias construções de sincronização reutilizáveis. Mesmo assim, um spinlock não é tão útil quanto parece. Ainda limita a simultaneidade. E desperdiça tempo de CPU sem fazer nada útil. Freqüentemente, uma escolha melhor é passar parte desse tempo fazendo algo especulativo - com a ajuda do SpinWait.

### Estrutura SpinWait

A estrutura System.Threading.SpinWait oferece suporte para espera baseada em rotação. Você pode usá-la quando um thread tiver de esperar pela sinalização de um evento ou por uma condição específica. No entanto, quando o tempo de espera real for menor do que o tempo necessário, use um identificador de espera ou bloqueie o thread. Usando o SpinWait, você pode especificar um curto período de tempo para girar enquanto espera e, em seguida, gerar (por exemplo, aguardando ou em espera) somente se a condição não for atendida no tempo especificado.

```csharp
bool someBoolean = false;
int numYields = 0;

// First task: SpinWait until someBoolean is set to true
Task t1 = Task.Factory.StartNew(() =>
{
    SpinWait sw = new SpinWait();
    while (!someBoolean)
    {
        // The NextSpinWillYield property returns true if
        // calling sw.SpinOnce() will result in yielding the
        // processor instead of simply spinning.
        if (sw.NextSpinWillYield) numYields++;
        sw.SpinOnce();
    }

    // Az .NET Framework 4: After some initial spinning, SpinWait.SpinOnce() will yield every time.
    Console.WriteLine("SpinWait called {0} times, yielded {1} times", sw.Count, numYields);
});

// Second task: Wait 100ms, then set someBoolean to true
Task t2 = Task.Factory.StartNew(() =>
{
    Thread.Sleep(100);
    someBoolean = true;
});

// Wait for tasks to complete
Task.WaitAll(t1, t2);
```


### Semaphore

Um semáforo é como uma boate: tem uma certa capacidade, imposta por um segurança. Quando estiver cheio, não haverá mais pessoas entrando e uma fila se acumulará do lado de fora. Em seguida, para cada pessoa que sai, uma pessoa entra no início da fila. O construtor exige um mínimo de dois argumentos: o número de vagas atualmente disponíveis na boate e a capacidade total do clube.

Um semáforo com capacidade de um é semelhante a um Mutex ou lock, exceto que o semáforo não tem "proprietário" - ele é independente de thread. Qualquer thread pode chamar Release em um semáforo, enquanto que com o Mutex e o lock, somente o thread que obteve o bloqueio pode liberá-lo.

Um semáforo pode ser chamado de uma versão avançada do Mutex com recursos adicionais. O semáforo também nos ajuda a trabalhar com threads externos e identificar se um aplicativo é adquirido por um thread externo ou não. Mas, diferentemente do Mutex, o Semaphore permite que um ou mais threads entrem para executar sua tarefa com segurança de thread. Melhor característica do semáforo que podemos limitar o número de threads a inserir.

```csharp
static Semaphore s1 = new Semaphore(2, 2, "SemaphoreQuestpond");

static void Main(string[] args)
{
    if (IsInstance() == true)
    {
        Console.WriteLine("New Instance created...");
    }
    else
    {
        Console.WriteLine("Instance already acquired...");
    }

    Console.ReadLine();
}

static bool IsInstance()
{
    if (s1.WaitOne(5000, false) == false)
        return false;
    else
        return true;
}
```


Como você viu no código acima, criamos um limite de 2 threads para o objeto semáforo "s1" com o nome "SemaphoreQuestpond". Agora examinaremos o exemplo acima se o semáforo nos permite passar dois threads externos ao mesmo tempo, mantendo a segurança do thread.
1.	Primeiro crie o código fonte completo
2.	Vá para a pasta bin e clique no arquivo exe duas vezes
3.	Sem fechar o arquivo exe do arquivo de comando, clique no arquivo exe novamente

As duas primeiras linhas de comando abertas exibirão a mensagem como: Nova instância criada Todas as outras linhas de comando abertas exibirão mensagens como: Instância já adquirida.

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/semaphore.png" alt="Image" width="100%" />
</p>


### SemaphoreSlim

Esta é ujma versão da classe Semaphore (introduzida no Framework 4.0 ) que foi otimizado para atender às demandas de baixa latência da programação paralela. Também é útil no multithreading tradicional, pois permite especificar um token de cancelamento ao aguardar. No entanto, ele não pode ser usado para sinalização interprocessos. O semáforo incorre em aproximadamente 1 microssegundo na chamada WaitOne ou Release; O SemaphoreSlim incorre em cerca de um quarto disso.

SemaphoreSlim é uma versão avançada do Monitor. O SemaphoreSlim garante a segurança do thread com threads internos mas permite-nos passar um ou mais threads para executar sua tarefa. O SemaphoreSlim também fornece um limite avançado, no qual você pode limitar o número de threads para uma execução.

Os semáforos podem ser úteis para limitar a simultaneidade, impedindo que muitos threads executem uma parte específica do código de uma só vez. No exemplo a seguir, cinco threads tentam entrar em uma boate que permite apenas três threads ao mesmo tempo:

```csharp

static SemaphoreSlim _sem = new SemaphoreSlim(3);    // Capacity of 3

static void Main(string[] args)
{
    for (int i = 1; i <= 5; i++) new Thread(Enter).Start(i);

    Console.ReadKey();
}

static void Enter(object id)
{
    Console.WriteLine(id + " wants to enter");
    _sem.Wait();
    Console.WriteLine(id + " is in!");           // Only three threads
    Thread.Sleep(1000 * (int)id);               // can be here at
    Console.WriteLine(id + " is leaving");       // a time.
    _sem.Release();
}
```


Se a instrução Sleep estivesse executando E/S de disco intensivas, o SemaphoreSlim melhoraria o desempenho geral, limitando a atividade simultânea excessiva do disco rígido. Um SemaphoreSlim, se nomeado, pode abranger processos da mesma maneira que um Mutex.

### Classe ReaderWriterLockSlim

O problema com  a classe efetivamente descontinuada ReaderWriterLock está na sua implementação. Vários especialistas criticaram essa técnica e descobriram que, fora de cenários limitados, na verdade, é muito mais lenta que o método Monitor.Enter usado para obter um bloqueio exclusivo. O ReaderWriterLock dá maior prioridade aos threads do leitor do que os gravadores. Assim em cenários que tiver muitos leitores e apenas alguns escritores faz sentido utilizar o ReaderWriterLock. Mas e se você tiver escritores iguais ou mais, o processo de favorecer os leitores faz com que os threads dos escritores enfileirem e demorem muito tempo para serem concluídos.

Para resolver esses problemas relacionados à classe ReaderWriterLock, o .Net Framework 3.5 introduziu a classe ReaderWriterLockSlim. A classe System.Threading.ReaderWriterLockSlim concede acesso exclusivo a um recurso compartilhado para gravação e permite que vários threads acessem o recurso simultaneamente para leitura. Você talvez queira usar ReaderWriterLockSlim para sincronizar o acesso a uma estrutura de dados compartilhada que dá suporte a operações de leitura thread-safe, mas requer acesso exclusivo para realizar a operação de gravação. Quando um thread solicita acesso exclusivo (por exemplo, ao chamar o método ReaderWriterLockSlim.EnterWriteLock), o leitor subsequente solicita o bloqueio até que todos os leitores e gravadores existentes tenham saído do bloqueio e o gravador tenha entrado e saído do bloqueio.

No código a seguir, três threads continuamente enumeram uma lista, enquanto outros dois threads acrescentam um número aleatório à lista a cada segundo. Um bloqueio de leitura protege os leitores da lista e um bloqueio de gravação protege os gravadores da lista:

```csharp
static ReaderWriterLockSlim rw = new ReaderWriterLockSlim();
static List<int> items = new List<int>();
static Random rand = new Random();
static void Main(string[] args)
{
    new Thread(Read).Start();
    new Thread(Read).Start();
    new Thread(Read).Start();
    new Thread(Write).Start("A");
    new Thread(Write).Start("B");
    Console.Read();
}

static void Read()
{
    while (true)
    {
        rw.EnterReadLock();
        foreach (int i in items) Thread.Sleep(10);
        rw.ExitReadLock();
    }
}
static void Write(object threadID)
{
    while (true)
    {
        int newNumber = GetRandNum(50);
        rw.EnterWriteLock();
        items.Add(newNumber);
        rw.ExitWriteLock();
        Console.WriteLine("Thread " + threadID + " added " + newNumber);
        Thread.Sleep(100);
    }
}
static int GetRandNum(int max)
{
    lock (rand)
        return rand.Next(max);
}
```

Quando comparado a um bloqueio comum (Monitor.Enter/Exit), o ReaderWriterLockSlim é duas vezes mais lento.

### CONSTRUÇÕES DE SINALIZAÇÃO

Sinalização é quando um thread aguarda até receber notificação de outro. 

### Classes EventWaitHandle

A classe System.Threading.EventWaitHandle representa um evento de sincronização de thread. Um evento de sincronização pode estar em um estado não sinalizado ou sinalizado. Quando o estado de um evento não é sinalizado, um thread que chama a sobrecarga WaitOne do evento é bloqueado até que um evento seja sinalizado. O método EventWaitHandle.Set define o estado de um evento como sinalizado. EventWaitHandle é definido no namespace System.Threading e a tabela abaixo  lista os métodos mais comuns.

|     Método             |     Descrição                   |
|------------------------|--------------------------------|
|     EventWaitHandle    |     Construtor. Este método possui quatro sobrecargas   diferentes. No mínimo, você precisa especificar se o evento deve ser   sinalizado e se o evento deve ser redefinido manual ou automaticamente usando   a enumeração EventResetMode.                |
|     Dispose            |     Este é o método da interface IDisposable. Você   precisa chamar esse método para garantir que os recursos do SO sejam   liberados quando esse objeto não for mais necessário.                                                             |
|     Reset              |     Define o estado do evento para um estado sem   sinal, causando o bloqueio de threads.                                     |
|     Set                |     Define o estado do evento para o estado   sinalizado. Um ou mais threads em espera poderão continuar. Se o evento foi   criado como redefinição automática, apenas um thread será ativado para chamar   WaitOne sem ser bloqueado. Ou se houver threads já bloqueados como resultado   de uma chamada para WaitOne, apenas um thread será desbloqueado e o evento   será novamente sem sinal até que o método Set seja chamado novamente. Se o evento   foi criado como ManualReset, o evento será sinalizado até que Reset seja   chamado nesse evento.    |
|     WaitOne            |     Bloqueia o thread atual se o evento não tiver   sinal. Quando esse evento é sinalizado, se ele foi criado como redefinição   automática, ele desbloqueia o thread e redefine o evento no estado não   sinalizado.      |

No Windows, você pode usar EventWaitHandle para a sincronização entre processos. Para fazer isso, crie uma instância EventWaitHandle que representa um evento de sincronização do sistema nomeado usando um dos construtores EventWaitHandle que especificam um nome ou o método EventWaitHandle.OpenExisting.

Aqui está um exemplo de uso desta classe. E, para ser mais preciso, é possível ver como corrigir a solução do conjunto de threads para garantir que você não esteja tentando ler o resultado do cálculo antes que o cálculo seja realmente concluído. O método original seria assim:

```csharp
static double ReadDataFromIO()
{
    // We are simulating an I/O by putting the current thread to sleep. 
    Thread.Sleep(5000);
    return 10d;
}

static double DoIntensiveCalculations()
{
    // We are simulating intensive calculations 
    // by doing nonsens divisions 
    double result = 100000000d;
    var maxValue = Int32.MaxValue;
    for (int i = 1; i < maxValue; i++)
    {
        result /= i;
    }

    return result + 10d;
}

static void RunInThreadPool()
{
    double result = 0d;
    // Create a work item to read from I/O
    ThreadPool.QueueUserWorkItem((x) => result += ReadDataFromIO());
    // Save the result of the calculation into another variable
    double result2 = DoIntensiveCalculations();
    // Calculate the end result
    result += result2;
    // Print the result
    Console.WriteLine("The result is {0}", result);
}
```

Uma possível solução usando sinalização é semelhante a esta:

```csharp
static void RunInThreadPoolWithEvents()
{
    double result = 0d;
    // We use this event to signal when the thread is don executing.
    EventWaitHandle calculationDone =
    new EventWaitHandle(false, EventResetMode.ManualReset);
    // Create a work item to read from I/O
    ThreadPool.QueueUserWorkItem((x) => {
        result += ReadDataFromIO();
        calculationDone.Set();
    });
    // Save the result of the calculation into another variable
    double result2 = DoIntensiveCalculations();
    // Wait for the thread to finish
    calculationDone.WaitOne();
    // Calculate the end result
    result += result2;
    // Print the result
    Console.WriteLine("The result is {0}", result);
}
```

O código anterior faz o seguinte:
1.	O código primeiro cria um objeto EventWaitHandle no estado não sinalizado.
2.	O código enfileira um novo item de trabalho. Depois de obter o primeiro resultado, você sinaliza o evento para indicar que o cálculo foi feito.
3.	No thread principal, você chama o segundo método.
4.	Após o retorno do segundo método, é necessário aguardar o primeiro cálculo, aguardando a sinalização do evento.
5.	Quando você recebe o sinal, sabe que possui o resultado, para que possa calcular o resultado final e mostrá-lo.

### riando um EventWaitHandle de processo cruzado

O construtor EventWaitHandle permite que um EventWaitHandle "nomeado" seja criado, capaz de operar em vários processos. O nome é simplesmente uma string e pode ser qualquer valor que não entre em conflito acidentalmente com o de outra pessoa! Se o nome já estiver em uso no computador, você obterá uma referência ao mesmo EventWaitHandle subjacente; caso contrário, o sistema operacional cria um novo. Aqui está um exemplo:

```csharp
EventWaitHandle wh = new EventWaitHandle(false, EventResetMode.AutoReset,"MyCompany.MyApp.SomeName");
```

Se dois aplicativos executassem esse código, eles poderiam sinalizar um ao outro: o identificador de espera funcionaria em todos os threads nos dois processos.

### AutoResetEvent, ManualResetEvent e ManualResetEventSlim

O .NET fornece duas classes que herdam de EventWaitHandle: AutoResetEvent e ManualResetEvent. Ambas as classes têm apenas um construtor e nenhum método ou propriedade própria definida. Nos dois casos, o construtor utiliza um parâmetro booleano que especifica se o evento é sinalizado inicialmente. O comportamento de um EventWaitHandle que foi assinalado depende de seu modo de redefinição:
- **EventResetMode.AutoReset**: com este sinalizador o EventWaitHandle é redefinido, volta automaticamente para sem sinal, após liberar um único thread em espera (ser sinalizado) , exatamente como o método Monitor.Pulse. É como uma roleta/catraca/pedágio que permite que apenas um thread de cada vez seja sinalizado. 
- **EventResetMode.ManualReset**: com este sinalizador o EventWaitHandle permanece sinalizado até que seu método Reset seja chamado. É como um portão que é fechado até ser sinalizado e então permanece aberto até que alguém o feche. ManualResetEvent pode ser descrito como uma mangueira de água, uma vez aberta, ela deixa tudo passar até que você a feche.
- **System.Threading.ManualResetEventSlim**: é uma alternativa leve para ManualResetEvent.


### AutoResetEvent

Um AutoResetEvent é como uma catraca de ticket: a inserção de um ticket permite que exatamente uma pessoa passe. O "Auto" no nome da classe refere-se ao fato de que uma catraca aberta é fechada automaticamente ou "redefinida" depois que alguém avança, um tíquete é inserido chamando o método Set. Quando um thread atinge WaitOne(),bloqueia a catraca, e espera até que outras chamadas de thread sejam definidas(). O AutoResetEvent (catraca) é redefinido automaticamente quando o thread em espera observa que o evento é sinalizado (definido). 

Além de conveniente, se você estiver reutilizando o evento várias vezes, ele tem uma aplicação prática: se houver vários threads aguardando um evento de redefinição automática, apenas um deles será ativado quando o evento for definido. Se um número de threads chamar WaitOne, uma fila será construída na catraca. (Como ocorre com os bloqueios, a justiça da fila às vezes pode ser violada devido a nuances no sistema operacional). Um ticket pode vir de qualquer thread; em outras palavras, qualquer thread (desbloqueado) com acesso ao objeto AutoResetEvent pode chamar Set para liberar um thread bloqueado.

O AutoResetEvent permite que os threads se comuniquem entre si sinalizando. Normalmente, essa comunicação diz respeito a um recurso ao qual os threads precisam de acesso exclusivo. Você pode criar um AutoResetEvent de duas maneiras. O primeiro é via seu construtor:

```csharp
var auto = new AutoResetEvent(false);
```

Podemos controlar o estado inicial de um AutoResetEvent inserindo um valor booleano no construtor. Passar true para o construtor é equivalente a chamar imediatamente Set nele. A segunda maneira de criar um AutoResetEvent é a seguinte:

```csharp
var auto = new EventWaitHandle(false, EventResetMode.AutoReset);
```

O AutoResetEvent também pode ser usado com o método estático: WaitAll () e WaitAny (). A seguir um aplicativo de console simples para demonstrar esta classe.

```csharp
public class Process
{
    AutoResetEvent auto;
    public Process()
    {
        auto = new AutoResetEvent(false);
        Thread t1 = new Thread(new ThreadStart(akshay));
        Thread t2 = new Thread(new ThreadStart(csharpcorner));
        t1.Start();
        t2.Start();
        auto.Set();
        Thread.Sleep(1000);
        auto.Set();
    }
    void akshay()
    {
        auto.WaitOne();
        for (int i = 0; i < 10; i++)
        {
            Thread.Sleep(500);
            Console.WriteLine("Akshay Teotia");
        }
    }
    void csharpcorner()
    {
        auto.WaitOne();
        for (int i = 0; i < 10; i++)
        {
            Thread.Sleep(500);
            Console.WriteLine("csharpcorner.com");
        }
    }
}
```

Se Set for chamado quando nenhum thread estiver aguardando, o identificador permanecerá aberto pelo tempo necessário até que algum thread chame WaitOne. Esse comportamento ajuda a evitar uma condição de corrida entre um cabeçalho da catraca e um thread que insere um ticket. No entanto, chamar Set repetidamente em uma catraca na qual ninguém está esperando não permite que todos possam entrar de uma vez: apenas uma pessoa seguinte é liberada e os ingressos extras são "desperdiçados".

A redefinição de chamada em um AutoResetEvent fecha a catraca (caso esteja aberta) sem esperar ou bloquear.

WaitOne aceita um parâmetro opcional de tempo limite, retornando false se a espera terminar devido a um tempo limite em vez de obter o sinal. Chamar o WaitOne com um tempo limite de 0 testa se um identificador de espera está "aberto", sem bloquear o chamador. Porém, lembre-se de que isso redefine o AutoResetEvent, se estiver aberto.

### Sinalização AutoResetEvent bidirecional

Digamos que queremos que o thread principal sinalize um thread de trabalho três vezes seguidas. Se o thread principal simplesmente chamar Conjunto em uma alça de espera várias vezes em rápida sucessão, o segundo ou terceiro sinal poderá se perder, pois o trabalhador pode demorar para processar cada sinal.

A solução é que o thread principal aguarde até que o trabalhador esteja pronto antes de sinalizá-lo. Isso pode ser feito com outro AutoResetEvent, da seguinte maneira:

```csharp
static EventWaitHandle _ready = new AutoResetEvent(false);
static EventWaitHandle _go = new AutoResetEvent(false);
static readonly object _locker = new object();
static string _message;

static void Main(string[] args)
{
    new Thread(Work).Start();

    _ready.WaitOne();                  // First wait until worker is ready
    lock (_locker) _message = "ooo";
    _go.Set();                         // Tell worker to go

    _ready.WaitOne();
    lock (_locker) _message = "ahhh";  // Give the worker another message
    _go.Set();
    _ready.WaitOne();
    lock (_locker) _message = null;    // Signal the worker to exit
    _go.Set();

    Console.ReadKey();
}

static void Work()
{
    while (true)
    {
        _ready.Set();                          // Indicate that we're ready
        _go.WaitOne();                         // Wait to be kicked off...
        lock (_locker)
        {
            if (_message == null) return;        // Gracefully exit
            Console.WriteLine(_message);
        }
    }
}
```


Aqui, estamos usando uma mensagem nula para indicar que o trabalhador deve terminar. Com threads que funcionam indefinidamente, é importante ter uma estratégia de saída!

### Fila produtor/consumidor AutoResetEvent

Uma fila de produtor / consumidor é um requisito comum no thread. Eis como funciona:
- Uma fila é configurada para descrever itens de trabalho - ou dados nos quais o trabalho é executado.
- Quando uma tarefa precisa ser executada, ela é colocada na fila, permitindo que o chamador continue com outras coisas.
- Um ou mais threads de trabalho são conectados em segundo plano, selecionando e executando itens na fila.

A vantagem desse modelo é que você tem um controle preciso sobre quantos threads de trabalho executam ao mesmo tempo. Isso permite limitar o consumo não apenas do tempo da CPU, mas também de outros recursos. Se as tarefas executam E / S de disco intensivas, por exemplo, você pode ter apenas um thread de trabalho para evitar a fome do sistema operacional e de outros aplicativos. Outro tipo de aplicativo pode ter 20. Você também pode adicionar e remover trabalhadores dinamicamente ao longo da vida da fila. O próprio conjunto de threads do CLR é um tipo de fila de produtor / consumidor.

Uma fila de produtor/consumidor normalmente mantém itens de dados nos quais (a mesma) tarefa é executada. Por exemplo, os itens de dados podem ser nomes de arquivos e a tarefa pode ser criptografar esses arquivos.

No exemplo abaixo, usamos um único AutoResetEvent para sinalizar um trabalhador, que aguarda quando a tarefa fica sem tarefas (em outras palavras, quando a fila está vazia). Encerramos o trabalhador enfileirando uma tarefa nula:

```csharp
class ProducerConsumerQueue : IDisposable
{
    EventWaitHandle _wh = new AutoResetEvent(false);
    Thread _worker;
    readonly object _locker = new object();
    Queue<string> _tasks = new Queue<string>();

    public ProducerConsumerQueue()
    {
        _worker = new Thread(Work);
        _worker.Start();
    }

    public void EnqueueTask(string task)
    {
        lock (_locker) _tasks.Enqueue(task);
        _wh.Set();
    }

    public void Dispose()
    {
        EnqueueTask(null);     // Signal the consumer to exit.
        _worker.Join();         // Wait for the consumer's thread to finish.
        _wh.Close();            // Release any OS resources.
    }

    void Work()
    {
        while (true)
        {
            string task = null;
            lock (_locker)
                if (_tasks.Count > 0)
                {
                    task = _tasks.Dequeue();
                    if (task == null) return;
                }
            if (task != null)
            {
                Console.WriteLine("Performing task: " + task);
                Thread.Sleep(1000);  // simulate work...
            }
            else _wh.WaitOne();         // No more tasks - wait for a signal
        }
    }
}
```


Para garantir a segurança do thread, usamos um bloqueio para proteger o acesso à coleção Fila <string>. Também encerramos explicitamente a alça de espera em nosso método Dispose, pois poderíamos criar e destruir muitas instâncias dessa classe na vida útil do aplicativo. Aqui está um método principal para testar a fila:

```csharp
using (ProducerConsumerQueue q = new ProducerConsumerQueue())
{
    q.EnqueueTask("Hello");
    for (int i = 0; i < 10; i++) q.EnqueueTask("Say " + i);
    q.EnqueueTask("Goodbye!");
}
```

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/producerconsumerqueue.png" alt="Image" width="400px" />
</p>

 

Depois de terminar com uma WaitHandles, você pode chamar o método Close para liberar o recurso do sistema operacional. Como alternativa, você pode simplesmente eliminar todas as referências à WaitHandles e permitir que o coletor de lixo faça o trabalho para você algum tempo depois (as WaitHandles implementam o padrão de descarte pelo qual o finalizador chama Close). Esse é um dos poucos cenários em que a confiança nesse backup é aceitável, porque os identificadores de espera têm uma carga leve do sistema operacional (delegados assíncronos contam exatamente com esse mecanismo para liberar o identificador de espera do IAsyncResult). Os identificadores de espera são liberados automaticamente quando um domínio de aplicativo é descarregado.

O Framework 4.0 fornece uma nova classe chamada BlockingCollection <T> que implementa a funcionalidade de uma fila de produtores / consumidores. Nossa fila de produtor/consumidor gravada manualmente ainda é valiosa - não apenas para ilustrar o AutoResetEvent e a segurança de threads, mas também como base para estruturas mais sofisticadas. Por exemplo, se desejássemos uma fila de bloqueio limitada (limitando o número de tarefas na fila) e também desejássemos oferecer suporte ao cancelamento (e remoção) de itens de trabalho na fila, nosso código forneceria um excelente ponto de partida. 

### ManualResetEvent

ManualResetEvent permite que os threads se comuniquem entre si através de sinalização. Normalmente, essa comunicação diz respeito a uma tarefa que um thread deve concluir antes que outros threads possam prosseguir. É como um portão que permite mais de um de cada vez. Quando um thread atinge WaitOne (), ele espera até que outro thread chame Set ().

Um ManualResetEvent é útil se você deseja ativar um monte de threads com um único evento. É útil para coisas como eventos de encerramento em que você não deseja redefinir o evento apenas porque observou o sinal. Se o significado do evento for mais parecido com um sinalizador, você poderá observá-lo sem alterar seu estado novamente para não sinalizado.

Quando um thread inicia uma atividade que deve ser concluída antes que outros threads prossigam, ele chama Reset para colocar ManualResetEvent no estado não sinalizado. Esse thread pode ser considerado como o controle do ManualResetEvent. Os threads que chamam WaitOne () no ManualResetEvent serão bloqueados, aguardando o sinal. Quando o thread de controle conclui a atividade, chama Set para sinalizar que os threads em espera podem prosseguir. Todos os threads em espera são liberados.

Depois de sinalizado, ManualResetEvent permanece sinalizado até que seja redefinido manualmente. Ou seja, as chamadas para WaitOne () retornam imediatamente. Como AutoResetEvent, podemos controlar o estado inicial do ManualResetEvent, inserindo um valor booleano no construtor, true se o estado inicial for sinalizado e false, caso contrário. ManualResetEvent também pode ser usado com os métodos estáticos: WaitAll () e WaitAny (). A seguir um aplicativo de console simples para demonstrar esta classe.

```csharp
class MyThread
{
    public Thread th;
    ManualResetEvent manualResetEvent;
    public MyThread(string name, ManualResetEvent e)
    {
        th = new Thread(this.run);
        th.Name = name;
        manualResetEvent = e;
        th.Start();
    }
    void run()
    {
        Console.WriteLine("Inside thread " + th.Name);
        for (int i = 0; i < 10; i++)
        {
            Console.WriteLine(th.Name);
            Thread.Sleep(50);
        }
        Console.WriteLine(th.Name + " Done!");
        manualResetEvent.Set();
    }
}

ManualResetEvent evtObj = new ManualResetEvent(false);
MyThread myThread = new MyThread("Event Thread 1", evtObj);
Console.WriteLine("Main thread waiting for event.");
// Wait for signaled event.
evtObj.WaitOne();
Console.WriteLine("Main thread received first event.");
evtObj.Reset();
myThread = new MyThread("Event Thread 2", evtObj);
// Wait for signaled event.
evtObj.WaitOne();
Console.WriteLine("Main thread received second event.");
Console.Read();
```

### ManualResetEventSlim

No Framework 4.0, há outra versão do ManualResetEvent chamada ManualResetEventSlim. O último é otimizado para curtos tempos de espera - com a capacidade de ativar a rotação para um número definido de iterações. Ele também possui uma implementação gerenciada mais eficiente e permite que uma espera seja cancelada por meio de um CancellationToken. No entanto, ele não pode ser usado para sinalização interprocessos. ManualResetEventSlim não inclui a subclasse WaitHandle; no entanto, expõe uma propriedade WaitHandle que retorna um objeto baseado em WaitHandle quando chamado (com o perfil de desempenho de um identificador de espera tradicional).

Aguardar ou sinalizar um AutoResetEvent ou ManualResetEvent leva cerca de um microssegundo (presumindo que não haja bloqueio). ManualResetEventSlim e CountdownEvent podem ser até 50 vezes mais rápidos em cenários de espera curta, devido à sua falta de confiança no sistema operacional e ao uso criterioso de construções giratórias (spinning). Na maioria dos cenários, no entanto, a sobrecarga das próprias classes de sinalização não cria um gargalo e, portanto, raramente é uma consideração.


### Wait Handles e o ThreadPool

Se seu aplicativo tiver muitos threads que passam a maior parte do tempo bloqueados em um identificador de espera, você pode reduzir a carga de recursos chamando ThreadPool.RegisterWaitForSingleObject. Este método aceita um delegado que é executado quando um identificador de espera é sinalizado. Enquanto aguarda, ele não amarra um fio:

```csharp
static ManualResetEvent _starter = new ManualResetEvent(false);
static void Main(string[] args)
{
    RegisteredWaitHandle reg = ThreadPool.RegisterWaitForSingleObject
                    (_starter, Go, "Some Data", -1, true);
    Thread.Sleep(5000);
    Console.WriteLine("Signaling worker...");
    _starter.Set();
    Console.ReadLine();
    reg.Unregister(_starter);    // Clean up when we’re done.
}

public static void Go(object data, bool timedOut)
{
    Console.WriteLine("Started - " + data);
    // Perform task...
}
```


Quando o identificador de espera é sinalizado (ou o tempo limite se esgota), o delegado é executado em um thread em pool.

Além do identificador de espera e do delegado, o RegisterWaitForSingleObject aceita um objeto de "caixa preta" que ele passa para o método delegado (como ParameterizedThreadStart), além de um tempo limite em milissegundos (–1 significando sem tempo limite) e um sinalizador booleano indicando se a solicitação é pontual e não recorrente.

O RegisterWaitForSingleObject é particularmente valioso em um servidor de aplicativos que deve lidar com muitas solicitações simultâneas. Suponha que você precise bloquear um ManualResetEvent e simplesmente chamar WaitOne:

```csharp
void AppServerMethod()
{
    _starter.WaitOne();
    // ... continue execution
}
```


Se 100 clientes chamarem esse método, 100 threads do servidor serão vinculados pela duração do bloqueio. Substituir _wh.WaitOne por RegisterWaitForSingleObject permite que o método retorne imediatamente, sem desperdiçar threads:

```csharp
void AppServerMethod2()
{
    RegisteredWaitHandle reg = ThreadPool.RegisterWaitForSingleObject
                    (_starter, Resume, null, -1, true);
}

static void Resume(object data, bool timedOut)
{
    // ... continue execution
}
```


O objeto de dados passado para Continuar permite a continuidade de qualquer dado temporário.

### Monitor (métodos Wait/Pulse/PulseAll) 

A classe de monitor possui dois métodos estáticos Wait and Pulse que fornecem um mecanismo de sinalização simples, resumidamente o Wait bloqueia até receber notificação de outro thread; Pulse fornece essa notificação. 

|     Método      |     Descrição                         |
|-----------------|--------------------------------------------------|
|     Pulse       |     Notifica o thread na fila de espera que o estado   do objeto bloqueado foi alterado, movendo o thread da fila de espera para a   fila de pronta.                              |
|     PulseAll    |     Notifica todos os threads em espera que o estado   do objeto bloqueado foi alterado, movendo todos os threads da fila de espera   para a fila de pronta.                   |
|     Wait        |     Libera o bloqueio exclusivo no objeto e bloqueia   o thread atual até recuperar o bloqueio. O thread atual será colocado na fila   de espera e ficará em estado de espera até outro thread chamar Pulse ou   PulseAll para que possa retomar sua execução    |

A Wait deve ser executada antes do Pulse para que o sinal funcione. Se o Pulse for executado primeiro, seu pulso será perdido e o Wait deverá aguardar um novo Pulse ou permanecer bloqueado para sempre. Isso difere do comportamento de um AutoResetEvent, em que seu método Set tem um efeito de "travamento" e, portanto, é eficaz se chamado antes do WaitOne. São as construções mais versáteis, mas são mais difíceis de usar corretamente do que outras primitivas de sincronização como AutoResetEvent. 

É necessário especificar um objeto de sincronização, uma instrução lock, ao chamar Wait ou Pulse. Se dois threads usarem o mesmo objeto, eles poderão sinalizar um ao outro. Se eles forem chamados enquanto não estiverem bloqueado antes de chamar Wait ou Pulse, eles lançarão a SynchronizationLockException. Por exemplo:

```csharp
readonly object key = new object();

// thread A
lock (key) Monitor.Wait(key);

// thread B
lock (key) Monitor.Pulse(key);
```


Quando um thread é temporariamente impedido de executar, ele chama Wait() Isso faz com que o thread entre em suspensão e o bloqueio desse objeto seja liberado, permitindo que outro thread use o objeto. Em um momento posterior, o thread adormecido é despertado quando outro thread entra no mesmo bloqueio e chama Pulse() ou PulseAll(). Uma chamada para Pulse() retoma o primeiro thread na fila de threads aguardando pelo bloqueio. Uma chamada para PulseAll sinaliza a liberação do bloqueio para todos os threads em espera.

Você pode ter notado um pequeno problema com o código acima. Se o thread A mantém a lock no objeto key, por que a thread B não é bloqueada quando tenta obter a lock? Obviamente, isso é tratado adequadamente. A chamada Wait no thread A libera o lock antes de aguardar. Isso permite que o thread B adquira o lock e a chamada Pulse. O thread A é retomado, mas precisa aguardar até o thread B liberar o lock, para que ele possa recuperá-lo e concluir a chamada Wait. Observe que Pulse nunca bloqueia.

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/lockowner.png" alt="Image" width="600px" />
</p>


A ready queue é a coleção de threads que aguardam um lock específico. Os métodos Monitor.Wait introduzem outra fila: waiting queue. Isso é necessário, pois esperar por um Pulse é diferente de esperar para adquirir um lock. Como a fila pronta, a fila de espera é FIFO.

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/readyqueue.png" alt="Image" width="400px" />
</p>

Essas filas podem levar a um comportamento inesperado. Quando Pulse ocorre, o cabeçalho da fila de espera é liberado e adicionado à fila de espera. No entanto, se houver outros threads na fila pronta, eles adquirirão o bloqueio antes do thread lançado. Isso é um problema, porque a linha que adquire o bloqueio pode alterar o estado em que a thread pulsada depende. A solução é usar uma condição while dentro da lockinstrução:

```csharp
readonly object key = new object();
bool block = true;

// thread A
lock (key)
{
    while (block)
        Monitor.Wait(key);
    block = true;
}

// thread B
lock (key)
{
    block = false;
    Monitor.Pulse(key);
}
```


O código acima é realmente uma implementação de um AutoResetEvent. Se você omitir a instrução  block = true no thread A, seria a ManualResetEvent. Se você usar um int vez de bool para a condição, seria um Semaphore. Isso mostra o quão versátil é esse padrão, pois mostra o motivo da regra na qual os bloqueios devem ser usados: eles protegem a variável de condição do acesso simultâneo. Bloqueios também são barreiras (barriers) de memória, portanto, você não precisa declarar as variáveis de condição como volatile. 
Você tem controle total sobre quais condições usar no loop while, ele resolve os problemas: 
1.	Se o thread B for executado antes do thread A Wait, o valor Pulse será perdido. No entanto, quando o thread A eventualmente é executado e adquire o bloqueio, a primeira coisa que faz é verificar a condição. O thread B já foi definido block como false, portanto, o thread A continua sem nunca chamar Wait.
2.	Resolve o problema das filas. Se o thread A for pulsado, ele sai da fila de espera e é adicionado à fila de espera. Se, no entanto, um thread diferente adquire o bloqueio e esse thread blockvolta true, agora não importa. Isso ocorre porque o thread A contorna o whileloop, encontra a condição para bloquear e é trueexecutado Waitnovamente.

Portanto, a regra geral é: use primitivas de nível superior, se elas se ajustarem. Se você precisar de um controle mais preciso, use os métodos Monitor com esse padrão para garantir a correção.

Geralmente, não há problema em usar PulseAll em vez de Pulse. Isso faz com que todos os threads em espera reavaliem suas condições e continuem ou retornem à espera. Desde que a avaliação da condição não seja muito cara, isso normalmente é aceitável. PulseAll também é útil onde você tem vários threads aguardando o mesmo objeto de sincronização, mas com condições diferentes.

Existem sobrecargas Wait que levam um parâmetro de tempo limite. Semelhante ao acima. Pode ajudar a evitar Waits presos ou perdidos Pulsereavaliando as condições regularmente.

Abaixo está um exemplo com o código fonte completo que demonstra a versatilidade desse padrão. Ele implementa uma fila de bloqueio que pode ser parada. Uma fila de bloqueio é uma fila de tamanho fixo. Se a fila estiver cheia, as tentativas de adicionar um item serão bloqueadas. Se a fila estiver vazia, as tentativas de remover um item serão bloqueadas. Quando Quit() é chamado, a fila é parada. Isso significa que você não pode adicionar mais itens, mas pode remover itens existentes até que a fila esteja vazia. Nesse ponto, a fila está concluída.

Este é um conjunto bastante complexo de condições. Você pode implementar isso usando uma combinação de construções de nível superior, mas seria mais difícil. O padrão torna essa implementação relativamente trivial.

```csharp
class BlockingQueue<T>
{
    readonly int _Size = 0;
    readonly Queue<T> _Queue = new Queue<T>();
    readonly object _Key = new object();
    bool _Quit = false;

    public BlockingQueue(int size)
    {
        _Size = size;
    }

    public void Quit()
    {
        lock (_Key)
        {
            _Quit = true;
            Monitor.PulseAll(_Key);
        }
    }

    public bool Enqueue(T t)
    {
        lock (_Key)
        {
            while (!_Quit && _Queue.Count >= _Size) Monitor.Wait(_Key);

            if (_Quit) return false;

            _Queue.Enqueue(t);
            Monitor.PulseAll(_Key);
        }
        return true;
    }

    public bool Dequeue(out T t)
    {
        t = default(T);

        lock (_Key)
        {
            while (!_Quit && _Queue.Count == 0) Monitor.Wait(_Key);

            if (_Queue.Count == 0) return false;

            t = _Queue.Dequeue();
            Monitor.PulseAll(_Key);
        }
        return true;
    }
}

internal static void Test()
{
    var q = new BlockingQueue<int>(4);

    // Producer
    new Thread(() =>
    {
        for (int x = 0; ; x++)
        {
            if (!q.Enqueue(x)) break;
            Trace.WriteLine(x.ToString("0000") + " >");
        }
        Trace.WriteLine("Producer quitting");
    }).Start();

    // Consumers
    for (int i = 0; i < 2; i++)
    {
        new Thread(() =>
        {
            for (; ; )
            {
                Thread.Sleep(100);
                int x = 0;
                if (!q.Dequeue(out x)) break;
                Trace.WriteLine("     < " + x.ToString("0000"));
            }
            Trace.WriteLine("Consumer quitting");
        }).Start();
    }

    Thread.Sleep(1000);

    Trace.WriteLine("Quitting");

    q.Quit();
}
```


### Classe CountdownEvent

O .NET 4 introduziu uma nova classe chamada CoundownEvent, definida no namespace System.Threading. O cenário de uso é direto: você precisa aguardar um número predefinido de threads para concluir seu trabalho. Antes do .NET 4, isso era implementado usando vários objetos EventWaitHandle e chamando o método WaitHandle.WaitAll. Como esse é um cenário comum, a Microsoft decidiu implementar essa funcionalidade no .NET. As tabelas abaixo listam os métodos e propriedades mais comuns de CoundownEvent.

|     Método            |     Descrição                                  |
|-----------------------|---------------------------------------------------|
|     CountdownEvent    |     Construtor que aceita como parâmetro um valor   inteiro chamado count, representando o número de sinais que precisa receber   antes de ser sinalizado.                            |
|     AddCount          |     Duas sobrecargas. Aumenta a contagem atual do   CountdownEvent em um, ou por um valor especificado. Se o objeto   CountdownEvent já estiver definido, esse método poderá gerar uma   InvalidOperationException.          |
|     Dispose           |     Este é o método da interface IDisposable. Você   deve chamar esse método para garantir que os recursos do SO sejam liberados quando   esse objeto não for mais necessário.                    |
|     Reset             |     Duas sobrecargas. Redefine o CurrentCount para o   valor de InitialCount ou para um valor especificado.                                        |
|     Signal            |     Duas sobrecargas. Registra um sinal com o   CountdownEvent, diminuindo o valor de CurrentCount por um ou por um valor   especificado.                                                  |
|     TryAddCount       |     Duas sobrecargas. Tenta incrementar CurrentCount   por um ou por um valor especificado. Este método não gera uma exceção, como   AddCount. Retorna verdadeiro ou falso para indicar o sucesso ou falha da   operação.    |
|     Wait              |     Seis sobrecargas. Bloqueia o thread atual até que   o CountdownEvent seja definido. As sobrecargas são usadas para chamar o   método com um token de cancelamento e/ou com um tempo limite.                              |

|     Propriedade     |     Descrição                           |
|---------------------|----------------------------------------------|
|     CurrentCount    |     Propriedade somente leitura que retorna o número   de sinais restantes necessários para definir o evento.       |
|     InitialCount    |     Propriedade somente leitura que retorna o número   de sinais inicialmente necessários para definir o evento.    |
|     IsSet           |     Propriedade somente leitura que retorna true se o   evento estiver definido.                                    |
|     WaitHandle      |     Propriedade somente leitura que retorna um   WaitHandle usado para aguardar a configuração do evento.           |


A classe System.Threading.CountdownEvent representa um evento definido quando a contagem é zero. Embora CountdownEvent.CurrentCount seja maior que zero, um thread que chama CountdownEvent.Wait é bloqueado. Chame CountdownEvent.Signal para diminuir a contagem de um evento.

Em contraste com ManualResetEvent ou ManualResetEventSlim, que você pode usar para desbloquear vários threads com um sinal de um thread, você pode usar CountdownEvent para desbloquear um ou mais threads com sinais de vários threads. CountdownEvent permite esperar mais de um thread. A classe é nova no Framework 4.0 e possui uma implementação eficiente totalmente gerenciada. Se você estiver executando uma versão anterior a este Framework, deverá implementar um CountdownEvent usando Wait e Pulse.

Para usar CountdownEvent, instancie a classe com o número de threads ou "contagens" nas quais você deseja esperar:

```csharp
var countdown  = novo CountdownEvent (3); // Inicialize com "count" de 3.
```


O sinal de chamada diminui a "contagem"; chamada Espera bloqueia até que a contagem desça para zero. Por exemplo:

```csharp
static CountdownEvent _countdown = new CountdownEvent(3);

static void Main(string[] args)
{
    new Thread(SaySomething).Start("I am thread 1");
    new Thread(SaySomething).Start("I am thread 2");
    new Thread(SaySomething).Start("I am thread 3");

    _countdown.Wait();   // Blocks until Signal has been called 3 times
    Console.WriteLine("All threads have finished speaking!");
    Console.ReadKey();
}
static void SaySomething(object thing)
{
    Thread.Sleep(1000);
    Console.WriteLine(thing);
    _countdown.Signal();
}
```


Às vezes, os problemas para os quais o CountdownEvent é eficaz podem ser resolvidos mais facilmente usando as construções de paralelismo estruturado (PLINQ e a classe Parallel).

Você pode recriar a contagem de um CountdownEvent ligando para AddCount. No entanto, se já atingiu zero, isso gera uma exceção: você não pode "cancelar o sinal" de um CountdownEvent chamando AddCount. Para evitar a possibilidade de uma exceção ser lançada, você pode chamar TryAddCount, que retornará false se a contagem regressiva for zero. Para cancelar a sinalização de um evento de contagem regressiva, chame Reset: isso cancela a sinalização da construção e redefine sua contagem para o valor original.

Como ManualResetEventSlim, CountdownEvent expõe uma propriedade WaitHandle para cenários em que alguma outra classe ou método espera um objeto com base em WaitHandle.

### Classe Barrier

Em um cenário multithread, há situações em que você gera vários threads e deseja garantir que eles cheguem todos em um determinado ponto antes que você possa continuar a execução do seu código. Um exemplo comum para esse cenário é o seguinte: Um grupo de amigos decide viajar de carro do ponto A ao ponto C, via ponto B. Eles querem começar a viajar juntos do ponto A e parar no ponto B; eles planejam começar juntos novamente para viajar e se encontrar no ponto final C. Alguns deles podem até decidir que não querem mais ir e voltar para casa.

A classe System.Threading.Barrier representa uma barreira de execução do thread. Um thread que chama o método Barrier.SignalAndWait sinaliza que atingiu a barreira e aguarda até que outros threads participantes atinjam a barreira. Quando todos os threads participantes atingem a barreira, eles prosseguem e a barreira é redefinida e pode ser usada novamente. 

Antes de analisar uma possível implementação, você precisa examinar o que o .NET pode oferecer para resolver esse tipo de problema. Uma maneira seria usar o evento Countdown, mas na verdade não está modelando o que você precisa! O .NET 4 introduziu uma nova classe chamada System.Threading.Barrier que lida com exatamente essas situações. As tabelas abixo listam alguns dos métodos e propriedades da classe.

|     Método                 |     Descrição                         |
|----------------------------|-----------------------------------------|
|     Barrier Constructor    |     Inicializa uma nova instância da classe Barrier.   Este método possui duas sobrecargas, ambas tomando como parâmetro o número de   participantes.     A segunda sobrecarga usa como parâmetro extra uma   Ação que será executada após todos os participantes terem chegado à barreira   em uma fase.    |
|     AddParticipant         |     Envie uma notificação para a Barreira de que   haverá mais um participante.                           |
|     AddParticipants        |     Envie uma notificação para a Barreira de que   haverá vários outros participantes.                        |
|     Dispose                |     Este é o método da interface IDisposable. Você   deve chamar esse método para garantir que os recursos do SO sejam liberados   quando esse objeto não for mais necessário.                    |
|     RemoveParticipant      |     Envia uma notificação para a Barreira de que   haverá menos um participante.                                        |
|     RemoveParticipants     |     Envia uma notificação para a Barreira de que   haverá menos participantes.                          |
|     SignalAndWait          |     Seis sobrecargas. Sinais de que um participante   alcançou a barreira e espera que todos os outros participantes também atinjam   a barreira. As sobrecargas são usadas para chamar o método com um token de   cancelamento e / ou com um tempo limite.                                                  |


Propriedades de System.Threading.Barrier

|     Propriedade              |     Descrição                   |
|------------------------------|--------------------------------|
|     CurrentPhaseNumber       |     Propriedade somente leitura que retorna o número   da fase atual da barreira.                            |
|     ParticipantCount         |     Propriedade somente leitura que retorna o número   total de participantes na barreira.                   |
|     ParticipantsRemaining    |     Propriedade somente leitura que retorna o número   de participantes na barreira que ainda não chegou.    |

Considere o seguinte snippet de código que usa a classe Barrier:

```csharp
var participants = 5;
Barrier barrier = new Barrier(participants + 1,
// We add one for the main thread.
b =>
{ // This method is only called when all the paricipants arrived.
    Console.WriteLine("{0} paricipants are at rendez-vous point {1}.",
    b.ParticipantCount - 1, // We substract the main thread.
    b.CurrentPhaseNumber);
});
for (int i = 0; i < participants; i++)
{
    var localCopy = i;
    Task.Run(() =>
    {
        Console.WriteLine("Task {0} left point A!", localCopy);
        Thread.Sleep(1000 * localCopy + 1); // Do some "work"
        if (localCopy % 2 == 0)
        {
            Console.WriteLine("Task {0} arrived at point B!", localCopy);
            barrier.SignalAndWait();
        }
        else
        {

            Console.WriteLine("Task {0} changed mind and went back!", localCopy);
            barrier.RemoveParticipant();
            return;
        }
        Thread.Sleep(1000 * (participants - localCopy)); // Do some "more work"
        Console.WriteLine("Task {0} arrived at point C!", localCopy);
        barrier.SignalAndWait();
    });
}
Console.WriteLine("Main thread is waiting for {0} tasks!",
barrier.ParticipantCount - 1);
barrier.SignalAndWait(); // Waiting at the first phase
barrier.SignalAndWait(); // Waiting at the second phase
Console.WriteLine("Main thread is done!");
```


Nesta amostra, você cria uma barreira para acompanhar os participantes que chegaram aos pontos de reunião. Você precisa inicializar a barreira com o número de participantes mais um. O participante extra é usado pelo thread principal.

Então você cria uma tarefa por participante. A instrução var localCopy = i captura o valor do iterador, para evitar problemas que possam aparecer. Apenas para tornar o cenário mais interessante, todas as outras tarefas “mudarão de idéia” e voltarão, mas não antes de informar as outras. O thread principal está chamando de barreira.SignalAndWait duas vezes, uma vez para cada fase.

### CONSTRUÇÕES DE SINCRONIZAÇÃO SEM BLOQUEIO

Anteriormente, dissemos que a necessidade de sincronização surge mesmo no simples caso de atribuir ou incrementar um campo. Embora o bloqueio sempre possa satisfazer essa necessidade, um bloqueio contido significa que um thread deve bloquear, sofrendo a sobrecarga de uma alternância de contexto e a latência de ser programado, o que pode ser indesejável em cenários altamente simultâneos e críticos para o desempenho. As construções de sincronização sem bloqueio do .NET Framework podem executar operações simples sem nunca bloquear, pausar ou aguardar.

Escrever código multithread nonblocking ou lock-free corretamente é complicado. As Memory barriers, em particular, são fáceis de errar (a palavra-chave volátil é ainda mais fácil de errar). Pense com cuidado se você realmente precisa dos benefícios de desempenho antes de descartar bloqueios comuns. Lembre-se de que adquirir e liberar um bloqueio não-necessário leva apenas 20ns em dias atuais.

As abordagens nonblocking também funcionam em vários processos. Um exemplo de onde isso pode ser útil está na leitura e gravação de memória compartilhada do processo.

```csharp
class Foo
{
    public int _answer;
    bool _complete;

    public void A()
    {
        _answer = 123;
        _complete = true;
    }

    public void B()
    {
        if (_complete) Console.WriteLine(_answer);
    }
}
```


Se os métodos A e B forem executados simultaneamente em diferentes threads, será possível que B escreva “0”? A resposta é sim - pelos seguintes motivos:
- O compilador, CLR ou CPU pode reordenar as instruções do seu programa para melhorar a eficiência.
- O compilador, CLR ou CPU pode introduzir otimizações de cache de forma que atribuições a variáveis não sejam visíveis para outros threads imediatamente.

Trabalhar com campos graváveis compartilhados sem bloqueios ou cercas está pedindo por problemas. Há muitas informações enganosas sobre esse tópico - incluindo a documentação do MSDN, que afirma que o MemoryBarrier é necessário apenas em sistemas multiprocessadores com pouca memória, como um sistema que utiliza vários processadores Itanium. Podemos demonstrar que as barreiras de memória são importantes nos processadores Intel Core-2 e Pentium comuns com o seguinte programa curto. Você precisará executá-lo com as otimizações ativadas e sem um depurador (no Visual Studio, selecione Release Mode no gerenciador de configuração da solução e inicie sem depuração):

```csharp
bool complete = false;
var t = new Thread(() =>
{
    bool toggle = false;
    while (!complete)
    {
        Console.WriteLine(!complete);
        toggle = !toggle;
    }
});
t.Start();
Thread.Sleep(1000);
complete = true;
t.Join();        // Blocks indefinitely
```


Este programa nunca termina porque a variável complete é armazenada em cache em um registro da CPU. Inserir uma chamada para Thread.MemoryBarrier dentro do loop while (ou travar a leitura concluída) corrige o erro.

Uma boa abordagem é começar colocando barreiras de memória antes e depois de cada instrução que lê ou grava um campo compartilhado e depois retira os que você não precisa. Se você não tiver certeza, deixe-o dentro. Ou melhor: volte a usar bloqueios!

### Thread.MemoryBarrier 

O C# e o tempo de execução são muito cuidadosos para garantir que essas otimizações não quebrem o código comum de thread único - ou o código multithread que faz uso adequado dos bloqueios. Fora desses cenários, você deve derrotar explicitamente essas otimizações criando barreiras de memória (também chamadas cercas de memória) para limitar os efeitos do reordenamento de instruções e do cache de leitura / gravação.

O tipo mais simples de barreira de memória é uma barreira de memória completa (full fence) que impede qualquer tipo de instrução reordenar ou armazenar em cache em torno dessa barreira. Chamar Thread.MemoryBarrier gera uma cerca completa; podemos corrigir nosso exemplo aplicando quatro cercas completas da seguinte maneira:

```csharp
public void MemoryBarrier_A()
{
    _answer = 123;
    Thread.MemoryBarrier();    // Barrier 1
    _complete = true;
    Thread.MemoryBarrier();    // Barrier 2
}

public void MemoryBarrier_B()
{
    Thread.MemoryBarrier();    // Barrier 3
    if (_complete)
    {
        Thread.MemoryBarrier();       // Barrier 4
        Console.WriteLine(_answer);
    }
}
```


As barreiras 1 e 4 impedem que este exemplo escreva "0". As barreiras 2 e 3 fornecem uma garantia de atualização: elas garantem que se B for executado após A, a leitura de _complete será avaliada como verdadeira.

Uma cerca completa (full fence) leva cerca de dez nanossegundos em um desktop. O seguinte gera implicitamente cercas completas:
- Instrução de bloqueio do C # (Monitor.Enter / Monitor.Exit)
- Todos os métodos da classe Interlocked 
- Retornos de chamada assíncronos que usam o conjunto de threads - incluem delegados assíncronos, retornos de chamada APM e continuações de tarefas
- Qualquer coisa que dependa de sinalização, como iniciar ou aguardar uma tarefa. Em virtude desse último ponto, o seguinte é seguro para threads:

```csharp
int x = 0;
Task t = Task.Factory.StartNew (() => x++);
t.Wait();
Console.WriteLine (x);    // 1
```


Você não precisa necessariamente de uma cerca completa com cada leitura ou gravação individual. Se tivéssemos três campos de resposta, nosso exemplo ainda precisaria de apenas quatro cercas:

```csharp
class Foo_Partial
{
    int _answer1, _answer2, _answer3;
    bool _complete;

    void A()
    {
        _answer1 = 1; _answer2 = 2; _answer3 = 3;
        Thread.MemoryBarrier();
        _complete = true;
        Thread.MemoryBarrier();
    }

    void B()
    {
        Thread.MemoryBarrier();
        if (_complete)
        {
            Thread.MemoryBarrier();
            Console.WriteLine(_answer1 + _answer2 + _answer3);
        }
    }
}
```


### Palavra-chave Volatile

Outra maneira (mais avançada) de resolver esse problema apresentado anteriormente relacionado ao campo _complete é utilizando outra classe no .NET Framework: System.Threading.Volatile. Essa classe possui um método especial de gravação e leitura, e esses métodos desabilitam as otimizações do compilador para que você possa forçar a ordem correta no seu código. O uso desses métodos na ordem correta pode ser bastante complexo, portanto, o .NET oferece a palavra-chave volátil que você pode aplicar a um campo. Você então alteraria a declaração do seu campo para isto:

```csharp
volatile bool _complete;
```

A palavra-chave volátil instrui o compilador a gerar uma cerca de aquisição em todas as leituras desse campo e uma cerca de liberação em todas as gravações nesse campo. Uma cerca de aquisição impede que outras leituras/gravações sejam movidas antes da cerca; uma barreira de liberação impede que outras leituras/gravações sejam movidas após a barreira. Essas “meias cercas” são mais rápidas que as cercas completas, porque dão ao tempo de execução e ao hardware mais espaço para otimização. O efeito da aplicação de voláteis a campos pode ser resumido da seguinte forma:

|     First   instruction    |     Second   instruction    |     Can   they be swapped?                 |
|----------------------------|-----------------------------|---------------|
|     Read                   |     Read                    |     No          |
|     Read                   |     Write                   |     No          |
|     Write                  |     Write                   |     No (The CLR ensures that write-write operations are never swapped,   even without the volatile keyword)    |
|     Write                  |     Read                    |     Yes!       |

Observe que a aplicação de volátil não impede que uma gravação seguida de uma leitura seja trocada, e isso pode criar quebra-cabeças. Joe Duffy ilustra bem o problema com o seguinte exemplo: se Test1 e Test2 forem executados simultaneamente em threads diferentes, é possível que a e b terminem com o valor 0 (apesar do uso de voláteis em x e y):


```csharp
class IfYouThinkYouUnderstandVolatile
{
    volatile int x, y;

    void Test1()        // Executed on one thread
    {
        x = 1;            // Volatile write (release-fence)
        int a = y;        // Volatile read (acquire-fence)
    }

    void Test2()        // Executed on another thread
    {
        y = 1;            // Volatile write (release-fence)
        int b = x;        // Volatile read (acquire-fence)
    }
}
```
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/volatile.png" alt="Image" width="400px" />
</p>

Isso representa um forte argumento para evitar a volatilidade: mesmo se você entender a sutileza neste exemplo, outros desenvolvedores trabalhando no seu código também a entenderão? Uma cerca completa entre cada uma das duas atribuições no Teste1 e Teste2 (ou uma trava) resolve o problema.

É bom estar ciente da existência da palavra-chave volátil, mas é algo que você deve usar apenas se realmente precisar. Como desativa certas otimizações do compilador, isso prejudica o desempenho. Também não é algo suportado por todas as linguagens .NET (o Visual Basic não suporta), por isso dificulta a interoperabilidade da linguagem. 

A palavra-chave volátil não é suportada com argumentos de passagem por referência ou variáveis locais capturadas: nesses casos, você deve usar os métodos VolatileRead e VolatileWrite.

### VolatileRead e VolatileWrite

Os métodos estáticos VolatileRead e VolatileWrite na classe Thread leem/gravam uma variável enquanto aplicam (tecnicamente, um superconjunto) as garantias feitas pela palavra-chave volátil. Suas implementações são relativamente ineficientes, pois geram cercas completas. 


### Interlocked

Tornar as operações atômicas é o trabalho da classe Interlocked que pode ser encontrada no namespace System.Threading. A classe Interlocked é usada para sincronizar o acesso de objetos de memória compartilhada entre vários threads. A classe intertravada fornece a seguinte operação útil na memória compartilhada:

|     Método             |     Descrição                            |
|------------------------|------------------------------------------|
|     Add                |     Adiciona dois inteiros de 32 ou 64 bits e   substitui o primeiro inteiro pela soma, como uma operação atômica.          |
|     CompareExchange    |     Compara o primeiro e o terceiro parâmetros de   igualdade e, se forem iguais, substitui o valor do primeiro parâmetro pelo   segundo parâmetro.    |
|     Decrement          |     Decrementa uma variável especi ﬁ cada e armazena   o resultado, como uma operação atômica.             |
|     Exchange           |     Define um objeto para um valor especificado e   retorna uma referência ao objeto original, como uma operação atômica.         |
|     Increment          |     Incrementa uma variável especi ﬁ cada e armazena   o resultado, como uma operação atômica.                  |
|     Read               |     Carrega um valor de 64 bits como uma operação   atômica e o retorna ao chamador. Isso é necessário apenas em plataformas de   32 bits              |

No exemplo anterior, o problema essencial era que as operações de adição(n = n + 1 ou n++) e subtração (num = num – 1 ou n--) não eram atômicas tanto para leitura quanto para gravação. Ao utilizar o Interlocked ficaria o seguinte:


```csharp
for (int i = 0; i < length; i++)
{
    Interlocked.Decrement(ref num); //Ou Interlocked.Increment(ref num);
}
```


O Interlocked garante que as operações de incremento e decremento sejam executadas atomicamente. Nenhum outro thread verá resultados intermediários. Obviamente, adicionar e subtrair é uma operação simples. Se você tiver operações mais complexas, ainda precisará usar um lock.

O Interlocked também oferece suporte à alternância de valores usando o método Exchange. Você usa esse método da seguinte maneira:

```csharp
if (Interlocked.Exchange(ref n, 1) == 0) { }
```


Esse código recupera o valor atual e o define imediatamente para o novo valor na mesma operação. Retorna o valor anterior antes de alterá-lo. A seguir um exemplo de uso de Interlocked.Exchange:

```csharp
//0 for false, 1 for true.
private static int usingResource = 0;
private const int numThreadIterations = 5;
private const int numThreads = 10;

static void Main(string[] args)
{
    Thread myThread;
    Random rnd = new Random();

    for (int i = 0; i < numThreads; i++)
    {
        myThread = new Thread(new ThreadStart(MyThreadProc));
        myThread.Name = String.Format("Thread{0}", i + 1);

        //Wait a random amount of time before starting next thread.
        Thread.Sleep(rnd.Next(0, 1000));
        myThread.Start();
    }

    Console.ReadKey();
}

private static void MyThreadProc()
{
    for (int i = 0; i < numThreadIterations; i++)
    {
        UseResource();

        //Wait 1 second before next attempt.
        Thread.Sleep(1000);
    }
}

//A simple method that denies reentrancy.
static bool UseResource()
{
    //0 indicates that the method is not in use.
    if (0 == Interlocked.Exchange(ref usingResource, 1))
    {
        Console.WriteLine("{0} acquired the lock", Thread.CurrentThread.Name);

        //Code to access a resource that is not thread safe would go here.

        //Simulate some work
        Thread.Sleep(500);

        Console.WriteLine("{0} exiting lock", Thread.CurrentThread.Name);

        //Release the lock
        Interlocked.Exchange(ref usingResource, 0);
        return true;
    }
    else
    {
        Console.WriteLine("{0} was denied the lock", Thread.CurrentThread.Name);
        return false;
    }
}
```


As operações matemáticas do Interlocked estão restritas a Incremento, Decremento e Adição. Se você deseja multiplicar - ou executar qualquer outro cálculo - você pode fazê-lo no estilo livre de bloqueio, usando o método CompareExchange (normalmente em conjunto com a espera em rotação). Este método primeiro verifica se o valor esperado está lá; se for, substitui-o por outro valor. O exmplo abaixo mostra o que pode dar errado ao comparar e trocar um valor em uma operação não atômica.

```csharp
int value = 1;
Task t1 = Task.Run(() =>
{
    if (value == 1)
    {
        // Removing the following line will change the output
        Thread.Sleep(1000);
        value = 2;
    }
});
Task t2 = Task.Run(() =>
{
    value = 3;
});
Task.WaitAll(t1, t2);
Console.WriteLine(value); // Displays 2
```


A tarefa t1 começa a executar e vê que o valor é igual a 1. Ao mesmo tempo, t2 altera o valor para 3 e, em seguida, t1 o altera de volta para 2. Para evitar isso, você pode usar bloqueios:


```csharp
object _lock = new object();
Task t1 = Task.Run(() =>
{
    lock (_lock)
    {
        if (value == 1)
        {
            // Removing the following line will change the output
            Thread.Sleep(1000);
            value = 2;
        }
    }
});
Task t2 = Task.Run(() =>
{
    lock (_lock)
    {
        value = 3;
    }
});
```


Ou com a seguinte instrução Interlocked:

```csharp
Interlocked.CompareExchange (ref value, newValue, compareTo);

	Que basicamente faz isso:

if(value==compareTo)
{
     value = newValue;
}
Task t1 = Task.Run(() =>
{
    Interlocked.CompareExchange(ref value, 2, 1);
});
```


Isso garante que comparar o valor e trocá-lo por um novo seja uma operação atômica. Dessa forma, nenhum outro thread pode alterar o valor entre compará-lo e trocá-lo. Interlocked.CompareExchange atualiza um campo com um valor especificado se o valor atual do campo corresponder ao terceiro argumento. Em seguida, ele retorna o valor antigo do campo, para que você possa testar se ele foi bem-sucedido comparando-o com o instantâneo original. Se os valores diferirem, isso significa que outro thread o antecipou; nesse caso, você gira e tenta novamente.

Todos os métodos da Interlocked geram uma barreira completa. Portanto, os campos que você acessa via Interlocked não precisam de cercas adicionais, a menos que sejam acessados em outros lugares do programa sem o Interlocked ou um bloqueio. Os métodos de intertravamento têm uma sobrecarga típica de 10 ns - metade da de um bloqueio não controlado. Além disso, eles nunca podem sofrer o custo adicional da alternância de contexto devido ao bloqueio. O outro lado é que usar o Interlocked dentro de um loop com muitas iterações pode ser menos eficiente do que obter um único bloqueio ao redor do loop (embora o Interlocked permita maior simultaneidade).

### System.Threading.CancellationTokenSource

A classe Task da suporte a cancelamento cooperativo e é totalmente integrado com a classe System.Threading.CancellationTokenSource e com a classe System.Threading.CancellationToken, que são novos no Framework 4. NET. Muitos dos construtores da classe System.Threading.Tasks.Task tem um CancellationToken como parâmetro de entrada. Muitas das sobrecargas StartNew e Run também possuem um CancellationToken.

### Cancelando Tasks

A partir do .NET Framework 4, o .NET Framework usa um modelo unificado para cancelamento cooperativo de operações assíncronas ou síncronas de longa execução. Este modelo é baseado em um objeto leve chamado token de cancelamento. Antes do .NET 4, as formas de cancelar uma operação em andamento eram inseguras. Eles incluíam abortar e interromper threads ou até abandonar operações nas quais você não estava mais interessado. Embora isso funcionasse na maioria das vezes, os cancelamentos foram a fonte de muitos erros.

Os cancelamentos fornecidos no .NET são cancelamentos cooperativos, o que significa que você pode enviar uma solicitação de cancelamento para outro thread, ou tarefa, mas é sua escolha atender à solicitação. Os recursos de cancelamento são implementados usando uma classe, CancellationTokenSource e uma estrutura, CancellationToken.  O objeto solicitante invoca uma ou mais operações canceláveis, por exemplo criando novos threads, itens de trabalho do ThreadPool ou tarefas, passa o token para cada operação. As operações individuais podem, por sua vez, passar cópias do token para outras operações. Posteriormente, o objeto solicitante que criou o token pode usá-lo para solicitar que as operações parem o que estão fazendo. Somente o objeto solicitante pode emitir a solicitação de cancelamento, e cada ouvinte é responsável por perceber a solicitação e respondê-la de forma apropriada e oportuna.

A estrutura de cancelamento é implementada como um conjunto de tipos relacionados, que estão listados na tabela a seguir.

|     Nome   de tipo                |     Descrição                      |
|-----------------------------------|-------------------|
|     CancellationTokenSource       |     O objeto que cria um token de cancelamento, e também emite o pedido   de cancelamento para todas as cópias desse token.                                                               |
|     CancellationToken             |     O tipo de valor leve passado a um ou mais ouvintes, normalmente como   um parâmetro de método. Os ouvintes monitoram o valor da propriedade IsCancellationRequested   do token por sondagem, retorno de chamada ou identificador de espera.          |
|     OperationCanceledException    |     As sobrecargas do construtor desta exceção aceitam CancellationToken   como um parâmetro. Os ouvintes podem, opcionalmente, lançar essa exceção para   verificar a origem do cancelamento e notificar aos outros que ela respondeu a   uma solicitação de cancelamento.    |

O cancelamento ocorre ao solicitar um código que chama o método CancellationTokenSource.Cancel e o delegado do usuário finaliza a operação. No entanto, uma operação pode ser finalizada:
1.	Simplesmente retornando do delegado;
2.	Chamando o método CancellationTokenSource.Cancel.

A seguir, são etapas gerais para implementar o modelo de cancelamento:
1.	**Instancie um CancellationTokenSource**, se um thread deseja ter a capacidade de cancelar operações subseqüentes precisa de um objeto CancellationTokenSource, que gerencia e envia uma notificação de cancelamento para os tokens de cancelamento individuais.
2.	**Obtenha um CancellationToken** da propriedade CancellationTokenSource.Token.
3.	**Passe o CancellationToken para cada tarefa ou thread** que escuta o cancelamento.
4.	Forneça um mecanismo para cada tarefa ou thread para responder ao cancelamento. Operação assíncrona cancelável significa uma operação que oferece suporte para cancelamentos ou um novo thread que será criada pelo thread atual. Isso normalmente é expresso na forma de um ou vários métodos sobrecarregados que aceitam um CancellationToken .
5.	**Chame o método CancellationTokenSource.Cancel** para fornecer uma notificação de cancelamento que cancela as operações canceláveis em andamento. Todas as operações em andamento podem usar o CancelationToken enviado como parâmetro para verificar se um cancelamento está pendente e responder de acordo ou ignorar a solicitação.

A classe CancellationTokenSource implementa a interface IDisposable. Certifique-se de chamar o método CancellationTokenSource.Dispose quando terminar de usar a fonte de token de cancelamento para liberar todos os recursos não gerenciados detidos.

```csharp
//1 - Instantiate a cancellation token source
using (CancellationTokenSource cts = new CancellationTokenSource())
{
    //2 - Get token from CancellationTokenSource.Token property
    CancellationToken token = cts.Token;

    //3 - Pass token to Task
    Task task = Task.Run(() =>
    {
        //4 - Mecanismo para cada tarefa ou thread para responder ao cancel
        while (!token.IsCancellationRequested)
        {
            Console.Write("*");
            Thread.Sleep(1000);
        }
    }, token);

    Console.WriteLine("Press enter to stop the task");
    Console.ReadLine();
    //5 - notify for cancellation
    cts.Cancel();
}

Console.WriteLine("Press enter to end the application");
```

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/cancellationtoken.png" alt="Image" width="400px" />
</p>
 

O CancellationToken é usado na tarefa assíncrona. O CancellationTokenSource é usado para sinalizar que a tarefa deve se cancelar. Nesse caso, a operação terminará quando o cancelamento for solicitado. Usuários externos da tarefa não verão nada diferente, pois a tarefa terá apenas um estado RanToCompletion. Se você deseja sinalizar para usuários externos que sua tarefa foi cancelada, você pode fazer isso lançando uma OperationCanceledException. O exemplo abaixo mostra como fazer isso.

```csharp
using (CancellationTokenSource cts = new CancellationTokenSource())
{
    CancellationToken token = cts.Token;

    Task task = Task.Run(() =>
    {
        while (!token.IsCancellationRequested)
        {
            Console.Write("*");
            Thread.Sleep(1000);

            token.ThrowIfCancellationRequested();
        }
    }, token);

    try
    {
        Console.WriteLine("Press enter to stop the task");
        Console.ReadLine();
        cts.Cancel();
        task.Wait();
    }
    catch (AggregateException e)
    {
	 Console.WriteLine("From AggregateException: " + task.Status);
        Console.WriteLine(e.InnerExceptions[0].Message);
    }
};

Console.WriteLine("Press enter to end the application");
```

<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/taskcancel.png" alt="Image" width="400px" />
</p>


Em vez de capturar a exceção, você também pode adicionar uma tarefa de continuação que é executada apenas quando a tarefa é cancelada. Nesta tarefa, você tem acesso à exceção lançada e pode resolvê-la, se apropriado. O exemplo a seguir mostra como seria uma tarefa de continuação.

```csharp
//3 - Pass token to Task
Task task = Task.Run(() =>
{
    while (!token.IsCancellationRequested)
    {
        Console.Write("*");
        Thread.Sleep(1000);
    }
}, token).ContinueWith((t) =>
{
    Console.WriteLine("From Continuation: " + t.Status);
    Console.WriteLine("You have canceled the task");
}, TaskContinuationOptions.OnlyOnRanToCompletion);

Console.WriteLine("Press enter to stop the task");
Console.ReadLine();
//5 - notify for cancellation
cts.Cancel();

```
<p align="center">
  <img src="https://raw.githubusercontent.com/shyoutarou/Exam-70-483_Gerenciar_fluxo/master/.github/endapp.png" alt="Image" width="400px" />
</p>

 
Observe que, embora .Cancel() tenha sido chamado, o task.Status da continuação é RanToCompletion. Observe também que nenhuma AggregationException é lançada. Isso mostra que apenas chamar .Cancel() da fonte do token não define o status da tarefa como Cancelado. Para o tratamento com o ContinueWith seja utilizado com um tratamento TaskContinuationOptions.OnlyOnCanceled

```csharp
Task task = Task.Run(() =>
        {
            //4 - Mecanismo para cada tarefa ou thread para responder ao cancel
            while (!token.IsCancellationRequested)
            {
                Console.Write("*");
                Thread.Sleep(1000);

                token.ThrowIfCancellationRequested();
            }
        }, token);

task.ContinueWith((t) =>
{
    Console.WriteLine("From Continuation: " + t.Status);
    Console.WriteLine("You have canceled the task");
}, TaskContinuationOptions.OnlyOnCanceled);

Console.WriteLine("Press enter to stop the task");
Console.ReadLine();
//5 - notify for cancellation
cts.Cancel();
```

Se você deseja cancelar uma tarefa após um certo período de tempo, pode usar uma sobrecarga de Task.WaitAny que leva um tempo limite.

```csharp
//5 - notify for cancellation
cts.CancelAfter(5000);
Thread.Sleep(5000);
Console.WriteLine();
Console.WriteLine("Task timed out after 5s: " + task.Status);
```


Vimos que Barriers podem ser usadas para coordenar a chegada de vários threads no mesmo ponto. Mas o que acontece se você quiser cancelar o rocedimento? O próximo exemplo de código faz exatamente isso.

```csharp
var participants = 5;
// We create a CancellationTokenSource to be able to initiate the cancellation
var tokenSource = new CancellationTokenSource();
// We create a barrier object to use it for the rendez-vous points
var barrier = new Barrier(participants,
b =>
{
    Console.WriteLine("{0} paricipants are at rendez-vous point {1}.",
                        b.ParticipantCount,
                        b.CurrentPhaseNumber);
                                });
for (int i = 0; i < participants; i++)
{
    var localCopy = i;
    Task.Run(() =>
    {
        Console.WriteLine("Task {0} left point A!", localCopy);
        Thread.Sleep(1000 * localCopy + 1); // Do some "work"
        if (localCopy % 2 == 0)
        {
            Console.WriteLine("Task {0} arrived at point B!", localCopy);
            barrier.SignalAndWait(tokenSource.Token);
        }
        else
        {
            Console.WriteLine("Task {0} changed its mind and went back!",
            localCopy);
            barrier.RemoveParticipant();
            return;
        }
        Thread.Sleep(1000 * localCopy + 1);
        Console.WriteLine("Task {0} arrived at point C!", localCopy);
        barrier.SignalAndWait(tokenSource.Token);
    });
}
Console.WriteLine("Main thread is waiting for {0} tasks!",
barrier.ParticipantsRemaining - 1);
Console.WriteLine("Press enter to cancel!");
Console.ReadLine();
if (barrier.CurrentPhaseNumber < 2)
{
    tokenSource.Cancel();
    Console.WriteLine("We canceled the operation!");
}
else
{
    Console.WriteLine("Too late to cancel!");
}
Console.WriteLine("Main thread is done!");
```
