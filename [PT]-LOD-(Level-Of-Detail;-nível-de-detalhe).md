## (isto é um rascunho)  

Use `<` e em seguida algum valor para fazer a peça só ser renderizada caso a câmera esteja MENOS do que aquela distância.  
Use `>` para o inverso.  

Por exemplo, `interior<1` fará o node do interior só ser renderizado quando estiver muito perto da câmera, se estiver um pouco longe ele vai desaparecer.  
  
`interior<5` ele será renderizado até uma boa distância.  
Assim você pode usar `>5` no modelo de baixa definição, por exemplo `interiorLOD>5`, para assim, quando o carro estiver um pouco longe, o interior normal sumir e o modelo de baixa definição ser renderizado no lugar dele.  

A configuração de distância de visão do menu muda os resultados.  

Ainda não é possível usar < e > ao mesmo tempo no mesmo node.  

_(isto é um rascunho)_