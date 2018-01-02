# Velocímetro digital
## Como funciona?
É um contador de velocidade digital no painel do veículo, seja carro, moto, avião etc.  

[Clique para assistir um vídeo](https://www.youtube.com/watch?v=flH3MLXlEP4)

Você define 10 peças, uma para cada número. O mod trabalhará para que os números apareçam de acordo com a velocidade do veículo. Você também define o local que apareça cada um dos 3 dígitos.  

É muito simples, não há mistério.  
[![](http://1.bp.blogspot.com/-zO--MQ59xMA/Wkv8uXCCtMI/AAAAAAAAQqQ/B2bexzeINJwqfSu4VbfS6nv19-VxfwOwwCK4BGAYYCw/s1600/gta-sa-vehfuncs-digital-speedo-f_digitalspeedo.png)](http://1.bp.blogspot.com/-zO--MQ59xMA/Wkv8uXCCtMI/AAAAAAAAQqQ/B2bexzeINJwqfSu4VbfS6nv19-VxfwOwwCK4BGAYYCw/s1600/gta-sa-vehfuncs-digital-speedo-f_digitalspeedo.png)  
* Dentro de `digits` deve haver os modelos dos dígitos de 0 à 9. **O nome dos nodes não importa, o que importa é a ordem, senão aparecerá números errados.**  
* `digit1`, `digit2` e `digit3` são dummies que definem a posição de cada dígito, onde `digit1` é "1", `digit2` é "10" e `digit3` é "100".  
* A posição do `digits` não importa, ele será deletado durante o jogo.  

## Exemplo
Baixe um exemplo de velocímetro digital totalmente adaptado e pronto para usar:  
[Download](https://drive.google.com/file/d/1XtVxsHmgNBxWV1ET0CpmIppf0xtoioZN/view)  
Basta importá-lo para o seu veículo utilizando ZModeler ou outro.  

## Detalhes
Os dígitos são peças comuns. Normalmente são criadas utilizando material de luz personalizada com Improved Vehicle Features (de preferência o material `light_allday_material` (cor 0011FF)), no entanto, caso realmente necessário, você também pode modelar os números e utilizar o material do farol do carro para acender junto com o farol.  
A velocidade do veículo é calculada de modo realista pela velocidade de rotação das rodas.  

**No momento:**  
Somente km/h;  
Não há como aplicar algum multiplicador para ajustar a velocidade à gosto;  

(WIP)