# Faróis abrindo, como no ZR-350 (RX-7)
## Utilidade
**Antes de prosseguir não deixe de ler a [Introdução](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BPT%5D-Introdu%C3%A7%C3%A3o).**  

Antes do VehFuncs a instalação de carros com este tipo de farol só era possível substituindo o zr350 ou configurando arquivos .ini em mods como Vehicle Special Abilities e fastman92 limit adjuster.  
VehFuncs possibilita que qualquer veículo rode esta função, sem configurar nenhum arquivo .ini.  
  
O sistema é completamente novo, isto é, você pode configurar a rotação e posição em todos os 3 eixos, além da velocidade, separadamente o lado esquerdo do direito, inclusive influenciando nos danos. Deste modo, é possível recriar com precisão qualquer tipo de farol.  
![](http://4.bp.blogspot.com/-uc0dF384Svo/XPYkkGN3M5I/AAAAAAAAVl0/kmt_RS2z4wMSBoiI4rkyUMXKrBYgJ1GLACK4BGAYYCw/s1600/gta-sa-mod-vehfuncs-poplights.jpg)  
![](http://4.bp.blogspot.com/-kRMOe__3VAc/XPY_SuqBJQI/AAAAAAAAVmA/aHcI-q_o5GYEW5RLfn1UiXFbKbDDMnTagCK4BGAYYCw/s1600/gta-sa-mod-vehfuncs-poplights.jpg)  

## Como usar
Use `f_popl` para o farol esquerdo, e `f_popr` para o farol direito.  
Isto é o bastante, **já irá funcionar** utilizando as configurações padrão, que é: velocidade 4 e rotacionar 30° no eixo X.  
  
Mas se você quiser configurar ao seu gosto, ele utiliza o novo padrão de configuração de animações do VehFuncs, ainda não escritas aqui, mas basta ver os exemplos:  

### Exemplos:  
`f_popl=ax25y2z3s4` — rotacionará um ângulo de 25° no eixo X, ao mesmo tempo, moverá 2cm no eixo Y e 3cm no eixo Z. Tudo acontecerá na velocidade "4".

### Dica:  
Se você configurar o lado esquerdo, mas não o direito, os valores do lado esquerdo serão usados no direito, assim não precisando reescrever as mesmas configurações dos dois lados. Isto é, por exemplo: `f_popl=ax25s4` e `f_popr`.  