### Critérios para avaliação

Os seguintes critérios medem o quanto a linguagem PHP pode ser efetiva: Legibilidade, Facilidade de escrita, Confiabilidade, Custo, Portabilidade.

### Legibilidade 

Um dos principais motivos de melhorar a linguagem é a legibilidade que ela apresenta, onde mesmo estando próxima a linguagem natural apresenta algumas deficiências em relação a tipagem, de forma que as variáveis não são declaradas com o seu tipo, e sim entendidas pelo compilador a partir do momento que recebem um valor, prejudicando assim o desenvolvedor no momento da leitura do código que precisa perder tempo tentando identificar o seu tipo caso sua IDE não o faça.

### Facilidade de escrita

O PHP sendo uma linguagem de alto nível e próxima da linguagem natural é relativamente simples em sua escrita, seguindo os conceitos de padrões de sintaxe e semântica de muitas outras linguagens muito populares que apresentam início e fim de funções, variáveis, classes e etc. de forma clara. A facilidade também está presente em declarações suprimidas de tipos de variáveis e estruturas de dados que não são necessárias agilizando assim no momento do primeiro desenvolvimento.

### Confiabilidade

Em relação a confiabilidade a linguagem tem alguns problemas, principalmente relacionado a um dos motivos destacado para a sua melhoria e já comentado no tópico de legalidade, a tipagem dos dados já que o programador é quem deve garantir que o dado será armazenado de forma certa e no tipo certo, utilizando de recursos como o _CAST_, pois o compilador não ira se importar em entender se o que deve ser armazenado deve ser uma **palavra** ou um **inteiro**, por exemplo, ele apenas o armazenará da jeito mais cômodo.

### Custo

A dificuldade de aprendizado é baixa, possuindo uma grande comunidade e tutorias na web. O custo do ambiente (sistema operacional, IDE, compiladores e requisitos mínimos da máquina de desenvolvimento) é baixo já que a maior parte pode ser adquirida de forma gratuita sem perder desempenho, os requisitos que não gratuitos, são de baixo investimento. 

### Portabilidade

Sendo o PHP uma linguagem para web e não sendo proprietária, sua portabilidade é quase total, assim podendo rodar em quase todo tipo de plataforma e/ou sistema operacional.

### Trade-Offs

De acordo com os tópicos a cima é possível identificar pontos onde o PHP trocou a confiabilidade, desempenho e legibilidade por uma maior facilidade de escrita. Pois a tipagem de variáveis e estruturas de dados acabou sendo deixada de lado para uma maior agilidade no desenvolvimento inicial, porem acaba prejudicando no momento da manutenção, leitura e confiabilidade do código já que é mais custoso para identificar cada informação, principalmente quando o código se torna extenso e complexo.