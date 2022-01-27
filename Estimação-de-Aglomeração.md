## Introdução
A estimação da aglomeração no projeto é feita a partir de adaptações de um modelo criado e previamente treinado por Xiyang Liu em seu [github](https://github.com/xiyang1012/Local-Crowd-Counting). Assim, utiliza-se ele para extrair de uma imagem a quantidade de pessoas presentes nela e um mapa de contagem de pessoas, como mostra figura 1 e 2.

<p align="center">
  <img src="https://raw.githubusercontent.com/edgebr/huawei-smart-cities-wiki/main/wiki_images/Aglomera%C3%A7%C3%A3o/agg.jpg?token=GHSAT0AAAAAABQHMH2AWP4EBLCGJUWCMMIGYPYFHUQ"   width="700"/>
  <font size="2">
  <figcaption> <br/>Figura 1: Imagem com a contagem de pessoas.
  </figcaption>
  </font>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/edgebr/huawei-smart-cities-wiki/main/wiki_images/Aglomera%C3%A7%C3%A3o/lcm.jpg?token=GHSAT0AAAAAABQHMH2A7K3AOK24LJRYQ2ICYPYFICQ"  width="700"/> 
  <font size="2">
  <figcaption> <br/>Figura 2: O mapa de contagem de pessoas relativo a imagem da Fig. 1.
  </figcaption>
  </font>
</p>



## Modelo
O modelo proposto por Xiyang Liu utiliza um novo alvo de aprendizagem denominado _Local Counting Map_ (LCM), que é um mapa dividido em pedaços (_patches_) em que cada pedaço apresenta um valor representando o número de multidão de presente nele. Assim, em posse desse mapa, é possível estimar o número total de pessoas presentes na imagem ao somar os valores de todos os pedaços.

Para a contagem utiliza-se uma estrutura de regressão que pode ser observada na figura 2.

<p align="center">
  <img src="https://raw.githubusercontent.com/edgebr/huawei-smart-cities-wiki/main/wiki_images/Aglomera%C3%A7%C3%A3o/model.PNG?token=GHSAT0AAAAAABQHMH2AKDZVOLZ3H5IWB4CWYPYFINQ" width="700"/>
  <font size="2">
  <figcaption> <br/>Figura 3: A visão geral do modelo de estimação de aglomeração.
  </figcaption>
  </font>
</p>



Para mais informações sobre o funcionamento do modelo, consulte o [artigo original](https://arxiv.org/pdf/2005.05776.pdf). 



