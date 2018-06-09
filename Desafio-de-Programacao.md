Introdução - Prolog

Linguagem declarativa lógica
Diferente do paradigma procedural, o programador define o problema e a linguagem cuida do resto de forma lógica.
Aplicada em inteligência artificial, solução de problemas lógicos, busca de dados inteligente.

Relações

Programas especificam relações entre objetos e suas propriedades
Diferente do conceito de orientação a objetos, um objeto Prolog não tem métodos e não há herança. Objetos são apenas coisas sobre as quais queremos relacionar.
Ao dizer “Vinicius tem um computador”, estamos declarando uma relação de posse entre os objetos Vinicius e o computador.
programador(Vinicius).
Quando perguntamos, "Vinicius possui um computador?" tentamos descobrir um relacionamento.
?- progamador(Vinicius).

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
Prolog tentar unificar os fatos entre seu banco de dados e a pergunta. Se achar termina a execução do seu objetivo sem nenhum retorno, caso contrário retorna um warning informando que os dados não bateram.

Em resumo, um programa em Prolog é composto de:
fatos sobre certos objetos
regras de inferência
perguntas sobre os objetos

Variáveis

As variáveis em Prolog servem para responder questões mais elaboradas, ou que podem assumir diversos valores. Por exemplo O que Vinicius gosta? ou então Quem mora em São Leopoldo?. Variáveis distinguem-se dos objetos por terem nomes iniciados com letra maiúscula ou underscore(_).

?- gosta(X, Vinicius)
Gosta = Programar, (é possível digitar “;” para a próxima solução)
Gosta = Computadores
. 
Conjunção e Disjunção (?)



















