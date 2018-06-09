Introdução - Prolog

Linguagem declarativa lógica
Diferente do paradigma procedural, o programador define o problema e a linguagem cuida do resto de forma lógica.
Aplicada em inteligência artificial, solução de problemas lógicos, busca de dados inteligente.

Relações

Programas especificam relações entre objetos e suas propriedades
Diferente do conceito de orientação a objetos, um objeto Prolog não tem métodos e não há herança. Objetos são apenas coisas sobre as quais queremos relacionar.
Ao dizer “Vinicius tem um computador”, estamos declarando uma relação de posse entre os objetos Vinicius e o computador.

`programador(Vinicius).`

Quando perguntamos, "Vinicius possui um computador?" tentamos descobrir um relacionamento.

`?- progamador(Vinicius).`

Relações Implícitas

Quando uma relação não é estabelecida de fato, podem ser definidas relações implícitas.
Exemplo: “Dois estudantes são colegas se ambos estudam na Unisinos e tem o mesmo professor.”
A proposição anterior pode ser reescrita como:  “X e Y são colegas se X e Y estudam na Unisinos e tem o mesmo professor e X não é o mesmo que Y.

Fatos

São propriedades de objetos ou relacionamentos entre eles. Por exemplo: “Vinicius possui um computador” é representado em Prolog como: possui(vinicius,computador).

Note que:
Nomes de relacionamentos e objetos são escritos em minúsculo.
Um ponto final, deve terminar um fato.

Perguntas

Digamos que queiramos saber se Vinicius possui um computador, escrevemos em Prolog: ? - possui(vinicius,computador).	
Prolog tentar unificar os fatos entre seu banco de dados e a pergunta. Se achar, retorna “true”, caso contrário retorna “false”.
Nem sempre o retorno ne

Em resumo, um programa em Prolog é composto de:
fatos sobre certos objetos
regras de inferência
perguntas sobre os objetos

Variáveis

As variáveis em Prolog servem para responder questões mais elaboradas, ou que podem assumir diversos valores. Por exemplo O que Vinicius gosta? ou então Quem mora em São Leopoldo?. Variáveis distinguem-se dos objetos por terem nomes iniciados com letra maiúscula ou underscore(_).

. 

Conjunção e Disjunção (?)

























Z is X + Y


MC336 - Paradigmas de programação - Prolog - João Meidanis




Uma pergunta em Prolog tem a forma: ?- possui(maria, livro). Estamos perguntando se Maria possui o livro. Prolog tenta unicar o fato da pergunta com os fatos do banco de dados. Dois fatos se unicam se têm o mesmo predicado e os mesmos argumentos na mesma ordem. Se Prolog achar um fato que unica com a pergunta, vai responder sim. Caso contrário, responderá não.

1.5 Variáveis 



1.7 Regras 

Uma regra é uma armação geral sobre objetos e seus relacionamentos. Por exemplo, suponha que queremos representar a seguinte dependência entre fatos: Pedro gosta de todo mundo que gosta de vinho, o que pode ser reescrito como: 10 Pedro gosta de X se X gosta de vinho. Em Prolog, regras consistem de uma cabeça e um corpo. A cabeça e o corpo são conectados pelo símbolo :- formado por dois pontos e hífen. O :- procuncia-se se. A dependência acima seria escrito como: gosta(pedro, X) :- gosta(X, vinho). Note que regras também terminam com ponto nal.



APOSTILA: INTRODUÇÃO À PROGRAMAÇÃO EM LÓGICA - Alexandre de Andrade Barbosa e Joseluce de Farias Cunha

1.2 Como Prolog funciona? Um programa Prolog constitui-se de uma coleção de fatos (base de dados) e regras (relações lógicas), esses ítens descrevem o domínio de um determinado problema. Esta descrição do problema é avaliada por um interpretador, o qual utilizando um motor de inferência realiza deduções em busca de conclusões válidas para consultas realizadas pelos usuários. 
