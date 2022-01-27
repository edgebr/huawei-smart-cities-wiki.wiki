## Base de dados 
A base de dados utilizada nesse projeto consiste em 39.853 imagens contendo 91.731 objetos anotados. A Figura 1 destaca a distribuição dos tipos de objetos anotados, sendo 68.309 o número de pessoas, 11.617 o de armas e 11.805 o de capacetes. Podendo ser acessada pelo seguinte link: [base de dados](https://drive.google.com/file/d/1v_mlDpH1__JvjCNClapnC6T1cw27UyTp/view?usp=sharing). 

Como dito anteriormente, a base é constituída de imagens que priorizam a presença de pessoas, capacetes e armas. As qualidades das imagens variam de acordo com o aparelho que as estava captando, mas seguem o padrão de serem capturadas por câmeras de vigilância, sendo essa uma característica obrigatória para imagem estar na base.

<p align="center">
  <img src="https://raw.githubusercontent.com/edgebr/huawei-smart-cities-wiki/main/wiki_images/Base%20de%20Dados/graph_pt.png?token=GHSAT0AAAAAABOQMTDW35S3S2PXRWZ4UJCEYPZINMQ" width="700"/>
</p>
<p align="center">
Figura 1: Distribuição das classes dos objetos anotados
</p>

<p align="center">
  <img src="https://github.com/edgebr/huawei-smart-cities-wiki/blob/main/wiki_images/Base%20de%20Dados/s1.png?raw=true" />
</p>
<p align="center">
Figura 2: Cenários anotados que exibem as distinções entre os dados obtidas
</p>

### Pessoas

Uma consequência de se procurar itens manuseados por humanos em sua maioria é ter uma grande magnitude de entidades classificadas como pessoas. A base contém pessoas em diversas posições e ângulos, pois as câmeras estão dispostas em inúmeras posições e as pessoas em foco estão realizando diferentes ações num mesmo contexto. 

<p align="center">
  <img src="https://raw.githubusercontent.com/edgebr/huawei-smart-cities-wiki/main/wiki_images/Base%20de%20Dados/s2_single.png?token=GHSAT0AAAAAABOQMTDXOYOZIZXJDRP5BYMEYPZIQ5A" />
</p>
<p align="center">
Figura 3: Exemplos de imagens contendo pessoas
</p>

Além do foco em indivíduos, a base também visa fortalecer o modelo de detecções de aglomerações, em outras palavras, mesmo que os indíviduos estejam amontoados de forma a não serem detectados como entidades singulares, o valor como reforço positivo para o modelo de aglomerações ainda faz com que a imagem não seja negativa para o projeto como um todo.

<p align="center">
  <img src="https://raw.githubusercontent.com/edgebr/huawei-smart-cities-wiki/main/wiki_images/Base%20de%20Dados/s2%20_crowd.png?token=GHSAT0AAAAAABOQMTDWDVWGDIGOAZF3XYKIYPZIQUA" />
</p>
<p align="center">
  Figura 4: Exemplos de imagens contendo pessoas aglomeradas
</p>

### Armas

Os cenários que as armas aparecem não necessitam de outras entidades presentes, sendo detectadas em diversas situações. Além disso, por conta da variedade de qualidade das câmeras de vigilância e as suas formas de exibição, colorida ou não, existe uma dificuldade na detecção de armas em certos ângulos que as fazem parecer retângulos pretos gerando confusão para o modelo. No entanto, esse problema pode ser amenizado ao anotar as armas juntas das mãos do usuário, dando mais margem para detecção.  

<p align="center">
  <img src="https://github.com/edgebr/huawei-smart-cities-wiki/blob/main/wiki_images/Base%20de%20Dados/s3.png?raw=true" />
</p>
<p align="center">
  Figura 5: Exemplos de imagens contendo armas
</p>

As armas detectadas pelo modelo variam em tamanhos e cores, porém, como na maioria das vezes existe o reforço dela estar sendo segurada por uma mão, torna-se mais fácil detectá-las sem utilizar de classes específicas para elas.

<p align="center">
  <img src="https://github.com/edgebr/huawei-smart-cities-wiki/blob/main/wiki_images/Base%20de%20Dados/s3_gun.png?raw=true" />
</p>
<p align="center">
  Figura 6: Exemplos de imagens contendo armas em evidência
</p>

### Capacetes

A montagem da base dos capacetes não é muito distinta da base de armas, no entanto, o que torna mais fácil a composição da detecção das entidades como capacetes é o seu formato. Os capacetes possuem um formato padronizado, logo, a sua detecção é facilitada, mesmo que contenham cores diferentes, numa paleta maior que a de armas.

<p align="center">
  <img src="https://raw.githubusercontent.com/edgebr/huawei-smart-cities-wiki/main/wiki_images/Base%20de%20Dados/s4.png?token=GHSAT0AAAAAABOQMTDWG3HQTXU4QDTHAKBSYPZIRXQ" />
</p>
<p align="center">
  Figura 7: Exemplos de imagens contendo capacetes
</p>

Mesmo em um estado em que o capacete está aberto, sua delimitação continua mais fácil do que uma arma que se assegura no fato de estar sendo manuseada, o que pode causar problemas em larga escala.

<p align="center">
  <img src="https://raw.githubusercontent.com/edgebr/huawei-smart-cities-wiki/main/wiki_images/Base%20de%20Dados/s4_helmet.png?token=GHSAT0AAAAAABOQMTDXJ5VEL7PWIUJUNJTOYPZISAQ" />
</p>
<p align="center">
  Figura 8: Exemplos de imagens contendo capacetes em evidência
</p>
