### Abstração de dados

Abstração de dados no php é qualquer representação de dados no qual os detalhes da implementação são abstratos ou ocultos, esse processo é utilizado para esconder o modo de funcionamento de um objeto e apena exibir as informações de uma maneira compreensível.

Abaixo é mostrado um exemplo de utilização em uma classe e atributos abstratos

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

### Referências

http://php.net/manual/pt_BR/language.oop5.abstract.php

http://www.saviost.net/object-oriented-programming-oop-encapsulation-inheritance-polymorphism-abstraction/

https://codescracker.com/php/php-data-abstraction.htm

http://php.net/manual/pt_BR/language.oop5.abstract.php