# Aplicar características dentro do .dff
## Utilidade
**_Antes de prosseguir não deixe de ler a [Introdução](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BPT%5D-Introdução)._**  

Há casos em que o modelador deseja certas características ao veículo, como por exemplo algum motorista personalizado, controlar o nível de sujeira etc. Utilizando desta função em conjunto com o novo sistema de extras, tudo fica mais interessante:  
Vamos supor que você criou um caminhão, e quer que uma variação extra dele seja de gás, mas também deseja que, caso este extra seja selecionado, também aplique uma paintjob e um motorista personalizado.  
[![](http://2.bp.blogspot.com/-JjHpumytMcs/WkvtxejjAZI/AAAAAAAAQqA/AuHk3rS2oHMWcjXBmXs9DqAXan3JYtU0ACK4BGAYYCw/s600/gta-sa-vehfuncs-gas.jpg)](http://2.bp.blogspot.com/-JjHpumytMcs/WkvtxejjAZI/AAAAAAAAQqA/AuHk3rS2oHMWcjXBmXs9DqAXan3JYtU0ACK4BGAYYCw/s600/gta-sa-vehfuncs-gas.jpg)  
Assim, além do extra, também será aplicado um motorista (ID 50, originalmente um mecânico) e uma paintjob (1) para ter pintura de gás.  

Você pode ver este exemplo completo na página de [Extras Recursivos](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BPT%5D-Extras-Recursivos).  

## Como usar
Basta aplicar o nome da função em qualquer node dentro do .dff do veículo. Não há mistério, no entanto, lembre-se que **o jogo suporta nodes com até somente 23 caracteres**.  
Mesmo que não seja necessário, é altamente recomendado que você **use underline (`_`) para separar**, assim evitando imprevistos.  
Por exemplo `chassis_drv=50`, o VehFuncs procurará por `drv=`, encontrará, e trocará o ID do motorista pelo modelo de ID `50`.  
Você pode colocar em qualquer lugar, **exceto dentro de para-choques, portas etc**. Pode também criar um dummy novo para isso se preferir. De fato, o node nem precisa ter um resto de nome, funciona em qualquer caso. Sinta-se livre.  

## Por que dentro do .dff? Por que não arquivo separado?  
VehFuncs funciona processando todos os nodes do veículo em busca de funções. Aplicar as características direto no nome da peça é ótimo para o desempenho do mod, além do poder de usar isso junto com o sistema de extras, como dito acima, deixando o mod muito mais dinâmico.  
Utilizar scripts ou arquivos de configuração para veículos é ruim de várias formas, tanto para o desempenho do mod quanto para o trabalho do modelador. É muito mais interessante o modelador aplicar as características do veículo logo durante a criação dele e lançar o veículo sem nenhum arquivo adicional.

## Funções
### drv=ID
**Descrição:** Driver (motorista).  
**Parâmetros:** ID do modelo.  
**Exemplo:** `drv=50`, `drv=190`.  
**Em breve:** Será possível definir mais de uma possibilidade de motorista, por exemplo `drv=50,190` para selecionar ID 50 ou 190, ou então `drv=50-55` para selecionar entre 50 e 55.  

### pj=ID
**Descrição:** Paintjob / Remap (pintura).  
**Parâmetros:** ID da paintjob / remap (a partir de "1").  
**Exemplo:** Usar `pj=1` num Elegy aplicará o remap do arquivo "elegy1.txd". Originalmente o jogo suporta até 5 paintjobs. Se no futuro existir mods que aumentem este limite, você pode aplicar até 9 (caso isso acontecer, eu posso aumentar para 99).  
**Nota:** Ao aplicar a paintjob, também será aplicado a cor primária branca (1).

### drt=MIN-MAX
**Descrição:** Dirt (nível de sujeira).  
**Parâmetros:** Use números entre `0` e `9`, onde `0` é sem sujeira, e `9` é sujeira máxima. Geralmente é configurado separado com um traço, como `MÍNIMO-MÁXIMO` para assim aplicar de maneira aleatória, no entanto, você também pode usar `drt=NÚMERO`.  
**Exemplo:** `drt=0-3` aplica algum valor entre 0 e 3 de sujeira, ou seja, o veículo será limpo ou com pouca sujeira; `drt=6-9` aplica entre 6 e 9, ou seja, bem sujo; `drt=5` aplicará a metade de sujeira.  

### dexh=0|1
**Descrição:** Escapamento duplo (para fumaça dupla, é mesmo da flag do handling.cfg).  
**Parâmetros:** Use `1` para ativar e `0` para desativar a fumaça dupla no escapamento. Se não configurado, será usado a flag padrão do handling.  
**Exemplo:** `dexh=1` num [extra](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BPT%5D-Extras-Recursivos) de escapamento duplo.  
