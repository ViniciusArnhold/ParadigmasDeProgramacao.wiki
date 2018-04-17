### Critérios para avaliação

Os seguintes critérios medem o quanto a linguagem PHP pode ser efetiva: Legibilidade, Facilidade de escrita, Confiabilidade, Custo, Portabilidade.

### Legibilidade 

Um dos principais motivos de melhorar a linguagem é a legibilidade que ela apresenta, onde mesmo estando próxima a linguagem natural apresenta algumas características em relação a tipagem, de forma que as variáveis não são declaradas com o seu tipo, e sim entendidas pelo compilador a partir do momento que recebem um valor, podendo prejudicar ou ajudar o desenvolvedor no momento da leitura do código, já que por um lado não necessitar declarar o tipo da variável pode representar um código mais limpo, por outro lado, caso o desenvolvedor não possua uma ferramenta adequada para monitorar em tempo de codificação o tipo da variável irá fazer com que ele perca tempo desvendando manualmente tal informação.

### Facilidade de escrita

O PHP sendo uma linguagem de alto nível e próxima da linguagem natural é relativamente simples em sua escrita, seguindo os conceitos de padrões de sintaxe e semântica de muitas outras linguagens muito populares que apresentam início e fim de funções, variáveis, classes e etc. de forma clara. A facilidade também está presente em declarações suprimidas de tipos de variáveis e estruturas de dados que não são necessárias agilizando assim no momento do primeiro desenvolvimento.

### Confiabilidade

Em relação a confiabilidade a linguagem tem alguns problemas, principalmente relacionado a um dos motivos destacado para a sua melhoria e já comentado no tópico de legalidade, a tipagem dos dados já que o programador é quem deve garantir que o dado será armazenado de forma certa e no tipo certo, utilizando de recursos como o _CAST_, pois o compilador não ira se importar em entender se o que deve ser armazenado deve ser uma **palavra** ou um **inteiro**, por exemplo, ele apenas o armazenará da jeito mais cômodo.

### Custo

A dificuldade de aprendizado é baixa, possuindo uma grande comunidade e tutorias na web. O custo do ambiente (sistema operacional, IDE, compiladores e requisitos mínimos da máquina de desenvolvimento) é baixo já que a maior parte pode ser adquirida de forma gratuita sem perder desempenho, os requisitos que não gratuitos, são de baixo investimento. 

### Portabilidade

Sendo o PHP uma linguagem para web e não sendo proprietária, sua portabilidade é quase total, assim podendo rodar em quase todo tipo de plataforma e/ou sistema operacional.

### Trade-Offs

De acordo com os tópicos a cima é possível identificar pontos onde o PHP trocou a confiabilidade, desempenho e legibilidade por uma maior facilidade e agilidade de escrita. Ao deixar de lado tipagem de variáveis faz-se com que o desenvolvedor consiga ter maior foco em questões de semântica ao invés de sintaxe, criando assim a lógica de forma mais rápida e dinâmica, porem a confiabilidade do código que é escrito pode se tornar um problema já que o compilador que ficará a cargo de delegar o tipo das variáveis caso o desenvolvedor não tome parte disso com conversões explicitas, tornando também o software mais custoso em relação a desempenho e alocação de memória, já que o compilador poderá alocar mais memória que o necessário para determinado tipos de dados pois o mesmo não tem como saber o que será necessário no futuro.