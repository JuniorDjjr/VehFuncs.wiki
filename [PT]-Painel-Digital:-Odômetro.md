# Odômetro digital

## Como funciona?
**_Antes de prosseguir não deixe de ler a [Introdução](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BPT%5D-Introdução)._**  

É um contador de quilometragem digital no painel do veículo, seja carro, moto, avião etc.  

Você define 10 peças, uma para cada número. O mod trabalhará para que os números apareçam de acordo com a quilometragem do veículo. Você também define o local que aparecerá cada um dos dígitos.  

Funciona de maneira semelhante ao [velocímetro digital](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BPT%5D-Painel-Digital:-Velocímetro).  

É muito simples, não há mistério.  
![](http://2.bp.blogspot.com/-WBKqeujqflI/Xstm-B-U7kI/AAAAAAAAYpM/KsVgIE4YBN87sHJFUfZ1lfU1X3kYBRPvgCK4BGAYYCw/s400/0.png)  

* Tenha um node com nome `f_dodometer` como gatilho para indicar que ali temos um odometro digital.
* Dentro de `digits` deve haver os modelos dos dígitos de 0 à 9. O nome dos nodes não importa, o que importa é a ordem, senão aparecerá números errados.  
* Por exemplo `digit1` guarda o "1", `digit2` guarda o "10", guarda o `digit3` é "100" etc.
* A posição do `digits` não importa, ele será deletado durante o jogo.


## Configurações
### mph
Por padrão é contado em km (quilômetros). Coloque `_mph` no nome do node `f_dspeedo` para indicar que a contagem seja por milhas.  
**Exemplo:** `f_dodometer_mph`  

## no0
Coloque o `_no0` para não mostrar os zeros à esquerda.  
**Exemplo:** `f_dodometer_no0`  

## prec
Coloque o `_prec` seguido do número da precisão (entre `0` e `3`, sendo `1` o padrão) para mostrar diferentes precisões de valores à direita. O padrão (`1`) terá a precisão de 100 metros (ou seja, o último número à direita muda a cada 100 metros). `2` mudará a cada 10 metros etc.  
**Exemplo:** `f_dodometer_prec0`  

## Detalhes
Os dígitos são peças comuns. Normalmente são criadas utilizando material de luz personalizada com Improved Vehicle Features (de preferência o material `light_allday_material` (cor 0011FF)), no entanto, caso realmente necessário, você também pode modelar os números e utilizar o material do farol do carro para acender junto com o farol.  
A contagem é calculada de modo realista com a rotação das rodas.  