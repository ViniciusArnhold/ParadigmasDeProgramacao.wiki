### Abstração de dados

Abstração de dados no php é qualquer representação de dados no qual os detalhes da implementação são abstratos ou ocultos, esse processo é utilizado para esconder o modo de funcionamento de um objeto e apenas exibir as informações de uma maneira compreensível.

Abaixo é um exemplo da utilização de uma classe abstrata

```php
<?php
abstract class ClasseAbstrata
{
    // Esse método abstrato apenas define os argumentos requeridos
    abstract protected function prefixName($name);

}

class ClasseConcreta extends ClasseAbstrata
{

    // O método filho pode definir argumentos opcionais não presentes na assitura abstrata
    public function prefixName($name, $separator = ".") {
        if ($name == "Pacman") {
            $prefix = "Mr";
        } elseif ($name == "Pacwoman") {
            $prefix = "Mrs";
        } else {
            $prefix = "";
        }
        return "{$prefix}{$separator} {$name}";
    }
}

$class = new ClasseConcreta;
echo $class->prefixName("Pacman"), "\n";
echo $class->prefixName("Pacwoman"), "\n";
?>
```

Resultado do exemplo acima:

`Mr. Pacman `

`Mrs. Pacwoman`

### Abstração de controle

A abstração de controle no php segue a mesma linha de outras linguagens, de alto nível, associadas ao paradigma imperativo, se aproximando ainda mais da linguagem natural através da orientação a objeto. Outro fator que chama atenção é a generalização do tipo de suas variáveis.

Um exemplo simples é a associação de um valor a uma incógnita e sua subsequente utilização em uma função de forma simples e intuitiva devido as abstrações realizadas nos comandos e 
```php
<php
$a = 7;
$b = ($a + 7)*3;
echo $b;
?>
```
### Referências

http://php.net/manual/pt_BR/language.oop5.abstract.php

http://www.saviost.net/object-oriented-programming-oop-encapsulation-inheritance-polymorphism-abstraction/

https://codescracker.com/php/php-data-abstraction.htm

http://php.net/manual/pt_BR/language.oop5.abstract.php