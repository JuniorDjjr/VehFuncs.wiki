# Novo sistema de peças extras (variações)
## Utilidade
A atual sistema de variação de peças do GTA SA é muito limitado. Esta função visa eliminar estes limites.  
Funciona em um sistema totalmente novo (sem substituir o atual sistema de extras do jogo).

### Pontos fortes:
* Quantidade ilimitada de peças extras (originalmente é somente 5);
* Sistema recursivo: Quando um extra ser selecionado, ele selecionará um "filho", e assim por diante, criando um "agrupamento" de "categorias" onde um extra só aparecerá caso o outro aparecer;
* Você pode definir quantos extras de cada agrupamento serão selecionados;
* Possibilidade de adicionar extras em absolutamente qualquer lugar do veículo, como portas e para-choques (originalmente é só no "chassis"). Nota: Sistema de damage e rodas ainda não disponível;
* Possibilidade de adicionar extras também em trens (originalmente é possível em todos os tipos de veículos, exceto trens);
* Pode ser usado em conjunto com o sistema de [Características](https://github.com/JuniorDjjr/VehFuncs/wiki/Caracter%C3%ADsticas) para criar variar características de um veículo.

### Pontos ruins:
* Caso o jogador que baixar o seu mod de veículo não ter VehFuncs instalado, todos os extras ficarão visíveis por padrão.

## Básicos
A sintaxe básica é a seguinte:
[![](http://2.bp.blogspot.com/-jDHEZgvLSmA/Wix8EG-zKMI/AAAAAAAAQb4/JJ0wdom2kHskD6LJiN3r8wtfzC1SRr9OgCK4BGAYYCw/s1600/gta-sa-mod-vehfuncs-extras.png)](http://2.bp.blogspot.com/-jDHEZgvLSmA/Wix8EG-zKMI/AAAAAAAAQb4/JJ0wdom2kHskD6LJiN3r8wtfzC1SRr9OgCK4BGAYYCw/s1600/gta-sa-mod-vehfuncs-extras.png)
A imagem acima é auto-explicativa e já ensina todo o básico de como funciona.

### Gatilho 'f_extras'
`f_extras` é um "gatilho", ou seja, um node que representa o ponto inicial; ele sempre será visível, no entanto, não precisa existir nenhum modelo dentro dele, pode ser simplesmente um dummy (ou seja, um node vazio).  
Todos os "filhos" do `f_extras` serão considerado "extras". Tenha a nota de que eles podem ter absolutamente qualquer nome, não precisam se chamar "extras" como na imagem acima.  

### Sufixo ':'
Por exemplo, caso o node `extra:2` ser selecionado, ele selecionará `2` "filhos".  
Como você já deve ter imaginado, por padrão seleciona somente 1 "filho", portanto `extra` ou `extra:1` tem o mesmo efeito.  

### Características
É possível utilizar o sistema de [Características](https://github.com/JuniorDjjr/VehFuncs/wiki/Características) junto com extras, assim possibilitando o veículo ter certas características baseadas em quais extras foram selecionados.  
[![](http://1.bp.blogspot.com/-EMhUknOrZO4/WiyRP0tP9KI/AAAAAAAAQcU/G8PCmazUKCkCU3QIDXFpcgjG6wxGFM_nACK4BGAYYCw/s1600/gta-sa-mod-vehfuncs-extras-hierarchy.png)](http://1.bp.blogspot.com/-EMhUknOrZO4/WiyRP0tP9KI/AAAAAAAAQcU/G8PCmazUKCkCU3QIDXFpcgjG6wxGFM_nACK4BGAYYCw/s1600/gta-sa-mod-vehfuncs-extras-hierarchy.png)  
No exemplo acima,  
* O mod selecionará aleatoriamente o extra `gás` ou `carga`;
* Caso selecionar o `gás`, também aplicará um ID personalizado ao motorista (190) configurado no `drv=190` ("drv" de "driver") e a paintjob 1 configurado no `pj=1` (de "paintjob"), que seria uma pintura de caminhão de gás;
* E o que é aquele `:2`? É quantos extras "filhos" serão selecionados;
* Neste caso, os filhos do extra `gás` são `botijões` e `interior`, selecionará os 2;
* `botijões` tem 2 extras que contém variações de botijões, será selecionado e aparecerá 1 deles;
* `Interior` tem 3 extras e está configurado para selecionar 2 extras (`:2`), portanto selecionará 2 dos 3: `revistas` e/ou `garrafas` e/ou `pédecabra`. Caso selecionar `garrafas`, também há chance de selecionar `copo`;
* E caso não ser selecionado o `gás`? Será selecionado `carga`;
* Selecionando `carga`, o script aplicará um motorista personalizado de ID 160 ou 161;
* E temos 2 extras: `móveis` e `entulho`, onde caso for selecionado `entulho`, aplicará entre 7 e 9 níveis de sujeira ("drt", de "dirty" em inglês) (a configuração vai de 0 à 9).

Leia mais sobre [Características](https://github.com/JuniorDjjr/VehFuncs/wiki/Características).

(WIP)

