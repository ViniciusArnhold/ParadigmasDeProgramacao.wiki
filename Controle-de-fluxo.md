O conceito de controle de fluxo está diretamente ligado à questão da "ordem" na execução de um programa.

A ordem na execução de um programa é fundamental, pois determina o que será feito primeiro para realizar uma determinada tarefa.

Foram identificadas os seguintes controles no PHP juntamente com exemplos da sua utilização:

### Fluxo de Seleção

#### IF/ELSE

```php
if ($a > $b) {
echo "a is bigger than b";
} 
elseif ($a == $b) {
echo "a is equal to b";
} 
else {
echo "a is smaller than b";
}
```

#### SWITCH CASE

```php
switch ($i) {
case 0:
echo "i equals 0";
break;

case 1:
echo "i equals 1";
break;

case 2:
echo "i equals 2";
break;
}
```

### Fluxo de Iteração