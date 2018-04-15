## Proposta

**1.** Elaborem dois códigos que reflitam a avaliação realizada para os critérios: legibilidade e facilidade de escrita no DESAFIO 2;

**2.** Elaborem a representação em BNF ou EBNF de uma estrutura da linguagem;

**3.** Identifiquem	como é o gerenciamento da memória da linguagem e descrevam as vantagens e desvantagens.	


***

## Definições

### 1.

No php os parâmetros são dinâmicos de forma que uma função não exige que seja de um tipo especificado(int, bool, string...). Isso pode ser considerado uma coisa boa em muitos casos, no entanto isso pode acabar causando erros quando o programador não tem pleno conhecimento da linguagem.
Um caso comum de acontecer é quando um parâmetro de uma função é esperado que seja de um tipo e por falta de tratamento no código o tipo do parâmetro recebido é outro, assim causando resultados inesperados.

```php
class MinhaFantasticaClasse
{
    protected $array = [
        '1' => 'número 1',
        '2' => 'número 2',
        '3' => 'número 3',
    ];

    public function fazAlgumaCoisa($param1, $param2)
    {
        // Verifica se existe o elemento no array com índice igual ao $param1
        if (isset($this->array[$param1])) {
            echo 'Salvou alguem.';
        } else {
            echo 'Matou alguem.';
        }
    }
}

$class = new MinhaFantasticaClasse();
$class->fazAlgumaCoisa(['1'], 'param2');
```
Output: PHP Warning:  Illegal offset type in isset or empty in /arquivo.php on line 13
Matou alguem.

Como pode ser visto no código acima o parâmetro enviado na chamada do método "fazAlgumaCoisa" não foi do tipo esperado, e assim fez com que o resultado não fosse o esperado. Para que o erro não acontecesse deveria ser adicionada um código de verificação antes da chamada como por exemplo:
```php
$var = [1];
if (!is_array($var)) {
    $class->fazAlgumaCoisa($var, 'param2');
}
```
***
### 2. 
**BNF:** <while_stmt> ::= while (<logic_expr>): < stmt > endwhile;

**EBNF** : "switch" "(" expr ")" switch_case_list

switch_case_list = "{" [";"] {case_list} "}"
	| ":" [";"] {case_list} "endswitch" ";" ;

case_list = "case" expr ":|;" inner_statement*
    | "default" ":|;" inner_statement* ;

***