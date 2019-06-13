# Pedaleiras abrindo nas motos e bicicletas
## Utilidade
**Antes de prosseguir não deixe de ler a [Introdução](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BPT%5D-Introdu%C3%A7%C3%A3o).**  

Um pequeno detalhe para a sua moto, bicicleta ou quadriciclo: A pedaleira da frente abre caso tiver piloto, assim como a detrás caso tiver garupa. Normalmente você usará 4 destas peças nas suas motos.  

Assista um vídeo (versão antiga sem animação): https://youtu.be/ISWwoGEgJ7o

## Como usar
Use `f_fpeg1` para o piloto e `f_fpeg2` para o garupa.  
Isto é o bastante, **já irá funcionar** utilizando as configurações padrão, que é: velocidade 4 e rotacionar 90° no eixo X.  

Mas se você quiser configurar ao seu gosto, ele utiliza o novo padrão de configuração de animações do VehFuncs, ainda não escritas aqui, mas basta ver os exemplos:  

### Exemplos:  
`f_fpeg1=ax-80ay-80x1s4` — rotacionará um ângulo de -80° no eixo X e Y, ao mesmo tempo, moverá 1cm no eixo X. Tudo acontecerá na velocidade "4".  

Anteriormente a configuração era diferente, mas nas novas versões ainda funcionam, não se preocupe.  

Lembre-se que [o jogo tem limite de 23 caracteres no nome das peças](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BPT%5D-Introdu%C3%A7%C3%A3o), cuidado para não ultrapassar o limite.  

### Dica:  
Se você configurar o lado esquerdo, mas não o direito, os valores do lado esquerdo serão usados no direito, assim não precisando reescrever as mesmas configurações dos dois lados. Isto é, por exemplo: `f_fpeg1=ax-90ay-90s4` e `f_fpeg1`.  