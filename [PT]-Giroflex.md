# Escolher posição da luz da polícia
## Utilidade
**_Antes de prosseguir não deixe de ler a [Introdução](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BPT%5D-Introdução)._**  

Você já deve ter baixado um carro da polícia e a posição da luz do giroflex estava errada, certo?  

A posição das luzes da polícia é definida dentro do executável em vez de um dummy.  
Nesta solução, VehFuncs lhe possibilitará usar um dummy para informar onde a posição da luz será. Caso o dummy não exista, será usado a posição padrão.  
![](http://1.bp.blogspot.com/-GC_B5BZODaE/XG_7l-CwLKI/AAAAAAAAU7Y/kq6SzFWRNEM7IZ3UimpDCKK5I0IsDuWiQCK4BGAYYCw/s1600/gta-sa-mod-light-giroflex.jpg)   
VehFuncs não alterará nenhum funcionamento da luz, só mudará a posição!!!  


## Como usar

Use um dummy com nome `f_coplight` para definir a posição que será o início da luz.  
Isto é, o dummy será posicionado na parte lateral do giroflex:  
![coplight giroflex zmodeler](http://1.bp.blogspot.com/-pCoBMd2MLAw/XHACDnHoG_I/AAAAAAAAU7w/Y-dENq3Fn780YsAseETMIrxowf-xAN0UQCK4BGAYYCw/s1600/gta-sa-mod-vehfuncs-coplight.jpg)  
A luz andará até a mesma posição do outro lado do veículo, assim causando o efeito da luz andando até ou outro ponto.  Isto quer dizer que se você usar o dummy no centro do veículo, aparecerá simplesmente uma luz parada mudando de cor.  

Caso você queira definir qual é a posição "final" da luz, use um dummy filho com nome `outpoint` que informa a posição final. Não é comum, mas pode ser útil para criar giroflex de luz única.  

**Importante:** Por se tratar de um dummy que define um offset a partir da posição do veículo (e não do node pai), é altamente recomendado que você coloque o dummy no mesmo lugar onde é definido os dummies `exhaust`, `headlights`, `ped_frontseat` etc, senão a posição pode aparecer errada.  
