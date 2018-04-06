## Proposta

**1.** Elaborem dois códigos que reflitam a avaliação realizada para os critérios: legibilidade e facilidade de escrita no DESAFIO 2;

**2.** Elaborem a representação em BNF ou EBNF de uma estrutura da linguagem;

**3.** Identifiquem	como é o gerenciamento da memória da linguagem e descrevam as vantagens e desvantagens.	


***

## Definições

### 1.

class MyAwesomeClass
{
    protected $array = [
        '1' => 'número 1',
        '2' => 'número 2',
        '3' => 'número 3',
    ];

    public function doSomething($param1, $param2)
    {
        if (isset($this->array[$param1])) {
            echo 'Encontrou:'.$array[$param1];
        } else {
            echo 'Não encontrou o:'.$param2;
        }
    }
}

$class = new MyAwesomeClass();
$class->doSomething(['1'], 'param2');

Output: PHP Warning:  Illegal offset type in isset or empty in /home/felipe/htdocs/felipe/oi.php on line 13
Não encontrou o:param2

***
### 2. 
**BNF:** <while_stmt> ::= while (<logic_expr>): < stmt > endwhile;

**EBNF** : "switch" "(" expr ")" switch_case_list

switch_case_list = "{" [";"] {case_list} "}"
	| ":" [";"] {case_list} "endswitch" ";" ;

case_list = "case" expr ":|;" inner_statement*
    | "default" ":|;" inner_statement* ;

***