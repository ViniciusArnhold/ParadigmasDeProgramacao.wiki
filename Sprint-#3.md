## Proposta

**1.** Elaborem dois códigos que reflitam a avaliação realizada para os critérios: legibilidade e facilidade de escrita no DESAFIO 2;

**2.** Elaborem a representação em BNF ou EBNF de uma estrutura da linguagem;

**3.** Identifiquem	como é o gerenciamento da memória da linguagem e descrevam as vantagens e desvantagens.	


***

## Definições

***
### 2. 
**BNF:** <while_stmt> ::= while (<logic_expr>): < stmt > endwhile;

**EBNF** : "switch" "(" expr ")" switch_case_list

switch_case_list = "{" [";"] {case_list} "}"
	| ":" [";"] {case_list} "endswitch" ";" ;

case_list = "case" expr ":|;" inner_statement*
    | "default" ":|;" inner_statement* ;

***