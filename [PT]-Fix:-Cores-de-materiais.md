# Correção na pintura de materiais
## Entendendo
ZModeler, assim como qualquer outro software 3D, é possível selecionar a cor do material.  
[![](http://4.bp.blogspot.com/-C6oSs7ZNPKU/Wk08yX3HGsI/AAAAAAAAQsE/72MQ-Wn1WSo1_N2NVX3E5BQ2ugPYPcQxQCK4BGAYYCw/s1600/fix-zmodeler-material-editor-color.png)](http://4.bp.blogspot.com/-C6oSs7ZNPKU/Wk08yX3HGsI/AAAAAAAAQsE/72MQ-Wn1WSo1_N2NVX3E5BQ2ugPYPcQxQCK4BGAYYCw/s1600/fix-zmodeler-material-editor-color.png)  
No entanto, somente funcionará dentro do GTA SA caso...  
* O material está no mesmo node que contenha a pintura do veículo (cor primária, secundária etc) ou algum material de farol / lanterna.  
* O material tenha alguma textura.  
* Não tenha alcançado o limite de materiais pintáveis.  

Por este motivo, modeladores preferem utilizar texturas de cores para pintar as peças, o que não faz sentido e é errado por diversos motivos (Por exemplo: Não é necessário uma textura para cada cor; Sendo que a textura é somente uma cor, ela não tem nenhuma definição, portanto a textura não precisa ter alta definição, pode ser simplesmente 1 pixel, de fato, com uns 8 pixeis em linha você já tem um arco-iris inteiro; Se você coloca uma textura branca no material, na maioria dos casos, já é possível pintá-lo; Não é necessário textura branca ou preta, pois já estão disponíveis no vehicle.txd; entre outros motivos...)
[![](http://1.bp.blogspot.com/-hu1Hnd9p1ls/Wk1ISRR4Y2I/AAAAAAAAQsg/wayU2pk8-G4YOX-qY9om6M4qizf71a0agCK4BGAYYCw/s1600/gta-txd-textura-cor.png)](http://1.bp.blogspot.com/-hu1Hnd9p1ls/Wk1ISRR4Y2I/AAAAAAAAQsg/wayU2pk8-G4YOX-qY9om6M4qizf71a0agCK4BGAYYCw/s1600/gta-txd-textura-cor.png)  
Com objetivo de reduzir este mau comportamento dos modeladores de GTA SA, VehFuncs visa resolver absolutamente todos os problemas de pintar materiais, assim você pode facilmente usar a ferramenta de cor do ZModeler (ou 3DS Max, Blender etc) sem se preocupar, não mais necessitando de texturas adicionais.  
**Nota:** Peças instaladas pelo [Tuning Mod](https://www.mixmods.com.br/2016/08/Tuning-Mod-by-Junior-Djjr-v2.html) já incluem esta correção sem necessitar do VehFuncs.  

