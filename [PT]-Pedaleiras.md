# Footpegs opening on motorcycles and bicycles
## Utilidade
**Antes de prosseguir não deixe de ler a [Introdução](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BPT%5D-Introdu%C3%A7%C3%A3o).**  

Um pequeno detalhe para a sua moto ou bicicleta: A pedaleira da frente abre caso tiver piloto, assim como a detrás caso tiver garupa. Normalmente você usará 4 destas peças nas suas motos.  

Assista um vídeo: https://youtu.be/ISWwoGEgJ7o

## Como usar
Use `f_fpeg1` para o piloto e `f_fpeg2` para o garupa.  
Você precisa informar algum ângulo de rotação, podendo inclusive ter vários ao mesmo tempo.

### Exemplos:  
`f_fpeg1_ax=90` — rotacionará 90° no eixo X o pedal do piloto.  
`f_fpeg2_ay=-90` — rotacionará -90° no eixo Y o pedal do garupa.  
`f_fpeg2_ax=45_az=10` — rotacionará 45° no eixo X e 10° no eixo Z o pedal do garupa.  

Lembre-se que [o jogo tem limite de 23 caracteres no nome das peças](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BPT%5D-Introdu%C3%A7%C3%A3o), cuidado para não ultrapassar o limite.  
Lembre-se que Y no jogo é Z no ZModeler.  

Também é interessante notar que não é necessária a utilização de dummy.  