# Rotacionando com pedais
## Utilidade
**Antes de prosseguir não deixe de ler a [Introdução](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BPT%5D-Introdu%C3%A7%C3%A3o).**  

Anteriormente conhecido como "enh_scoop", pode ser usado para simular pedais aceleradores, abrir tampa "butterfly" do air scoop de um supercharger/blower, ou até mesmo simular o acelerador de uma moto.  
Também disponível o pedal de freio, da mesma forma.

Assista um vídeo: https://www.youtube.com/watch?v=9XJ2gU0l6FA  

## Como usar

Você precisa informar algum ângulo de rotação, podendo inclusive ter vários ao mesmo tempo.

### Exemplos:  
**Acelerador:**  
`f_gas_ax=90` — rotacionará 90° no eixo X.  
`f_gas_ay=-90` — rotacionará -90° no eixo Y.  
`f_gas_ax=45_az=10` — rotacionará 45° no eixo X e 10° no eixo Z.  
**Freio:**  
`f_brake_az=90` — Idem tudo acima.  

Lembre-se que [o jogo tem limite de 23 caracteres no nome das peças](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BPT%5D-Introdu%C3%A7%C3%A3o), cuidado para não ultrapassar o limite.  
Lembre-se que Y no jogo é Z no ZModeler.  

Também é interessante notar que não é necessária a utilização de dummy.  