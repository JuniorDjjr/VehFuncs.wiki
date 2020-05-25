# Peças que rodam
## Utilidade
**Antes de prosseguir não deixe de ler a [Introdução](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BPT%5D-Introdu%C3%A7%C3%A3o).**  

Você pode usar tanto em motores de carros quanto em hélices de drones; Tanto na ventilação do motor quanto em um ventilador interno de um caminhão.  
Você pode ajustar a velocidade com um multiplicador, basta adicionar `mu=FLOAT` no nome do node, por exemplo `mu=0.5` para a metade da velocidade.  
Também é possível definir o eixo de rotação com `_x` ou `_z` (o padrão é y).  
  
### f_gear
**Descrição:** Uma peça que gira com o motor ligado. Aumenta a velocidade de rotação com o pedal do acelerador.  
**Exemplos:** `f_gear`, `f_gear_mu=1.5`. Use `f_spin` para aviões e helicópteros.  

### fan
**Descrição:** Uma peça que gira com o motor ligado em velocidade constante.  
**Exemplos:** `f_fan`, `f_fan_mu=1.5`.  