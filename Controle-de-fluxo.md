O conceito de controle de fluxo está diretamente ligado à questão da "ordem" na execução de um programa.

A ordem na execução de um programa é fundamental, pois determina o que será feito primeiro para realizar uma determinada tarefa.

Foram identificadas os seguintes controles no PHP juntamente com exemplos da sua utilização:

### FLUXO DE SELEÇÃO

#### If/Else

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

#### Switch case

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

### FLUXO DE ITERAÇÃO

#### For

```php
 for ($i = 1; $i <= 10; $i++) {
  echo $i;
 }
```

#### For each

```php
 $arr = array(1, 2, 3, 4);
 foreach ($arr as &$value) {
  $value = $value * 2;
 }
```

#### While

```php
 $i = 1;
 while ($i <= 10) {
  echo $i++;
 }
```

#### Do while

```php
 $i = 0;
 do {
  echo $i;
 } while ($i > 0);
```

#### Continue

```php
 for ($i = 0; $i < 5; ++$i) {
  if ($i == 2)
   continue
  print "$i\n";
 }
```

#### Break

```php
 $arr = array('one', 'two', 'three', 'four', 'stop', 'five');
 while (list(, $val) = each($arr)) {
  if ($val == 'stop') {
   break;
  }
  echo "$val<br />\n";
 }
```

### TRATAMENTO DE EXCEÇÕES

#### Try/Catch

```php
<?php
 function checkNum($number) {
 if($number>1) {
  throw new Exception("Value must be 1 or below");
 }
 return true;
}

 try {
  checkNum(2);
  echo 'If you see this, the number is 1 or below';
}

catch(Exception $e) {
 echo 'Message: ' .$e->getMessage();
}
?>
```

#### Require

```php
<?php
 require('somefile.php');
?>
```

#### RECURSÃO

```php
function fatorial($n) {
 if ($n === 0) {
  return 1;
 }
 else {
 return $n * fatorial($n-1);
 }
{
```