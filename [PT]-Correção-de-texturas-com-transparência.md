# Corrigir texturas com máscara alfa
## Entendendo
O jogo aplica um modo de renderização da peça diferenciado caso ela tenha algum material com transparência alfa diferente de `255` (valor máximo), no entanto, é comum que modders usem texturas com transparência, e o jogo originalmente não faz esta correção nestes casos.  

## Correção
É possível corrigir universalmente, mas causa problemas em veículos anteriormente criados, portanto VehFuncs traz esta correção de modo manual, adicionando o caractere `*` no fim do nome do node, por exemplo `adesivo*`.  
![](https://2.bp.blogspot.com/-hzL2rr-OfFw/W3DwKaVGPeI/AAAAAAAAS-A/Ph3yxI9n76wUb2wUN5eBwL0NY4TMFg55gCK4BGAYYCw/s1600/gta-sa-vehfuncs-alpha-mask-fix.jpg)  
Mesmo que não seja nada "overkill", é bom evitar e procurar só alterar a ordem do node na hierarquia, mas não se preocupe tanto pois a diferença de desempenho é bem pequena.  