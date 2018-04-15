### BNF - While

<while_stmt> ::= while (<logic_expr>): < stmt > endwhile;

### EBNF - Switch

"switch" "(" expr ")" switch_case_list

switch_case_list = "{" [";"] {case_list} "}"
	| ":" [";"] {case_list} "endswitch" ";" ;

case_list = "case" expr ":|;" inner_statement*
    | "default" ":|;" inner_statement* ;
