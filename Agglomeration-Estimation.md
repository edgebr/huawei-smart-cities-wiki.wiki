## Introduction
Estimating the agglomeration in the project is made from adaptations of a model created and pre-trained by Xiyang Liu in his [github](https://github.com/xiyang1012/Local-Crowd-Counting). Thus, it's used to extract the number of people present from an image and its count map, as shown in Figures 1 and 2:
<p align="center">
  <img src="https://raw.githubusercontent.com/edgebr/huawei-smart-cities-wiki/main/wiki_images/Aglomera%C3%A7%C3%A3o/agg.jpg?token=GHSAT0AAAAAABQHMH2B6N6IPPDOYH7FWIH2YPYFJZQ"   width="700"/>
  <font size="2">
  <figcaption> <br/>Figure 1: Image with the people count.
  </figcaption>
  </font>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/edgebr/huawei-smart-cities-wiki/main/wiki_images/Aglomera%C3%A7%C3%A3o/lcm.jpg?token=GHSAT0AAAAAABQHMH2B6POMICCBGPJ673PWYPYFJSQ"  width="700"/> 
  <font size="2">
  <figcaption> <br/>Figure 2: The people count map related to the image in Fig. 1.
  </figcaption>
  </font>
</p>



## Model
The model proposed by Xiyang Liu uses a new learning target called Local Counting Map (LCM), a map divided into patches in which each patch has a value representing the number of people present in it. Thus, it is possible to estimate the total number of people by adding the values of all the patches.
A regression structure is used for counting, as shown in Figure 2.

<p align="center">
  <img src="https://raw.githubusercontent.com/edgebr/huawei-smart-cities-wiki/main/wiki_images/Aglomera%C3%A7%C3%A3o/model.PNG?token=GHSAT0AAAAAABQHMH2AKDZVOLZ3H5IWB4CWYPYFINQ" width="700"/>
  <font size="2">
  <figcaption> <br/>Figure 3: The overview of the agglomeration estimation model.
  </figcaption>
  </font>
</p>

See the [original article](https://arxiv.org/pdf/2005.05776.pdf) for more information on how the model works. 



