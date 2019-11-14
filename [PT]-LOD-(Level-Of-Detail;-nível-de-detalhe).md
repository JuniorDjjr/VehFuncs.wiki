## (isto é um rascunho)  

Use `<` e em seguida algum valor para fazer a peça só ser renderizada caso a câmera esteja MENOS do que aquela distância.  
Use `>` para o inverso.  

Por exemplo, `interior<1` fará o node do interior só ser renderizado quando estiver muito perto da câmera, se estiver um pouco longe ele vai desaparecer.  
  
`interior<5` ele será renderizado até uma boa distância.  
Assim você pode usar `>5` no modelo de baixa definição, por exemplo `interiorLOD>5`, para assim, quando o carro estiver um pouco longe, o interior normal sumir e o modelo de baixa definição ser renderizado no lugar dele.  

A configuração de distância de visão do menu muda os resultados.  

Ainda não é possível usar < e > ao mesmo tempo no mesmo node.  

Pra você ter uma noção da distância de cada valor (baseado em distância de visão máxima configurada no menu de gráficos):  
![](http://1.bp.blogspot.com/-2mICVtLxrys/Xc0bjIoJcZI/AAAAAAAAW5k/WoHAzeae_ZAZk46t6CWbtzNn2KPrbqeCwCK4BGAYYCw/s1600/gta-sa-vehfuncs-lod-system.jpg)

_(isto é um rascunho)_