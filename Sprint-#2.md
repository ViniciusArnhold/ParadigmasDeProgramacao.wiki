## Proposta

**1.** _Faça uma Planning para organizar o trabalho e dividir as tarefas;_

**2.** _Criem um Product Backlog: ele deve ser postado ao final do tempo do Desafio de hoje;_

**3.** _Definam qual será a ferramenta e o formato do conteúdo digital;_

**4.** _Para os grupos que vão MELHORAR uma linguagem:_

a. Identifiquem qual é o domínio da linguagem

b. Com base nos	critérios de avaliação das linguagens,identifiquem quais aspectos importantes da linguagem considera. Indique também possíveis trade-offs da linguagem;

c. Identifiquem	qual é a influência do projeto	da linguagem;

d. Identifiquem	qual é o método	de implementação da linguagem e justifiquem o por que;

e. Identifiquem	como é o ambiente de programação;

**7)** Disponibilizem as informações no conteúdo digital

## Definições

### 4a

***

Php é uma linguagem de de scripting com domínio WEB e com conceitos de orientação a objetos.

### 4b

***

> Critérios para avaliação

Os seguintes critérios medem o quanto a linguagem PHP pode ser efetiva: Legibilidade, Facilidade de escrita, Confiabilidade, Custo, Portabilidade.

> Legibilidade 

Um dos principais motivos de melhorar a linguagem é a legibilidade que ela apresenta, onde mesmo estando próxima a linguagem natural apresenta algumas deficiências em relação a tipagem, de forma que as variáveis não são declaradas com o seu tipo, e sim entendidas pelo compilador a partir do momento que recebem um valor prejudicando assim o desenvolvedor no momento da leitura do código que precisa perder tempo tentando identificar o seu tipo.

> Facilidade de escrita

O PHP sendo uma linguagem de alto nível e próxima da linguagem natural é relativamente simples em sua escrita, seguindo os conceitos de padrões de sintaxe e semântica de muitas outras linguagens muito populares que apresentam início e fim de funções, variáveis, classes e etc. de forma clara. A facilidade também está presente em declarações suprimidas de tipos de variáveis e estruturas de dados que não são necessárias agilizando assim no momento do primeiro desenvolvimento.

> Confiabilidade

Em relação a confiabilidade a linguagem tem alguns problemas, principalmente relacionado a um dos motivos destacado para a sua melhoria e já comentado no tópico de legalidade, a tipagem dos dados. Além disto tem problemas em relação a erros, ignorando-os e continuando sua execução. 

> Custo

A dificuldade de aprendizado é baixa, possuindo uma grande comunidade e tutorias na web. O custo do ambiente (sistema operacional, IDE, compiladores e requisitos mínimos da máquina de desenvolvimento) é baixo já que a maior parte pode ser adquirida de forma gratuita sem perder desempenho, os requisitos que não gratuitos, são de baixo investimento. 

> Portabilidade

Sendo o PHP uma linguagem para web sua portabilidade é quase total, não sendo proprietária e assim podendo rodar em quase todo tipo de plataforma e/ou sistema operacional.

> Trade-Offs

De acordo com os tópicos a cima é possível identificar pontos onde o PHP trocou a confiabilidade e legibilidade por uma maior facilidade de escrita. Pois a tipagem de variáveis e estruturas de dados acabou sendo deixada de lado para uma maior agilidade no desenvolvimento inicial, porem acaba prejudicando no momento da manutenção, leitura e confiabilidade do código já que é mais custoso para identificar cada informação, principalmente quando o código se torna extenso e complexo.

### 4c

***

A proposta de modificações apresentada no projeto, tem forte inspiração em linguagens como python e java, que possuem sintaxe legível e amigável, diversos tipos de dados, conversões de tipos e tratamentos de erros, além das estruturas de dados diversas.
Essas questões tornariam o PHP uma linguagem de programação muito mais atraente para novatos e até mesmo para programadores experientes, proporcionando uma maior curva de aprendizado e facilitando as boas práticas.

### 4d

***

O PHP é uma linguagem de Script interpretada pelo domínio WEB, ou seja pela servidor, diferente de outras linguagens como JavaScript que é transmite as informações junto com o HTML para o browser. No caso do PHP o código é interpretado pelo servidor, gera os resultados e após envia o HTML com estes resultados para o cliente, impedindo o acesso ao código fonte para aumentar a segurança.

### 4e

***

O ambiente de programação para php pode ser visto de maneira estranha por não precisar de apenas de si mesma ou de uma IDE para ser utilizado. Porém existem diversas opções de pacotes que compactam todas as necessidades para começar a trabalhar nessa linguagem, como AMP (Apache, MySQL, PHP) ou XAMPP(Apache, MySQLDB, PHP, Perl). A maioria das opções é gratuita e com uma comunidade ativa tanto para atualizações quanto para montar documentação e responder dúvidas.

Aqui vamos abordar as opções separadamente para um melhor controle e entendimento de cada uma.

Primeira é recomendado utilizar uma IDE para facilitar a programação de forma ágil, tratamento de erros e exceções em uma interface amigável. Para Linux, Windows e Mac há opções para o netbeans, eclipse, zen studio e komodo. Todas trazendo funções como mapeamento e auto-completar.

Como o php é focado em desenvolvimento web e na camada do servidor, será necessário um servidor web, podendo ser local ou remoto. Em geral o servidor HTTP Apache é utilizado para realizar uma simulação local, não sendo necessário contratar serviços de hospedagens. A instalação é simplificado e amigável, mas as configurações avançadas podem requerer um conhecimento um pouco mais aprofundado no funcionamento de redes.

Enfim o mecanismo php, que podem ser baixado direto do site(php.net). A versão atual é a 7.2.3.

Normalmente as aplicações precisam de um banco de dados, existindo várias opções dependendo do nicho e foco do projeto. Um dos bancos relacionais mais conhecidos é o Mysql, que oferece opções para todo desenvolvimento conceitual e físico do banco.

Por último, assim como o banco de dados, os módulos e bibliotecas podem ser adicionados ao ambiente para dar suporte ou adicionar funções que nativamente não estão no escopo da linguagem ou facilitar de tais. Como o GD ou pdo_mysql.

Com esses itens um bom ambiente pode ser construído para começar o desenvolvimento e estudos na linguagem php.
