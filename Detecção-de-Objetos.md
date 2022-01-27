## TensorFlow Object Detection API

A [API](https://github.com/tensorflow/models/tree/master/research/object_detection) de Detecção de Objetos do Tensorflow dispõe de vários modelos pré-treinados, como `efficientdet` e `ssd_mobilenet_v2_fpnlite`.

- Utilizamos a versão TF2, cujo passo-a-passo de instalação encontra-se [aqui](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/tf2.md).
- Os modelos pré-treinados encontram-se [aqui](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/tf2_detection_zoo.md).
- Nosso script de treinamento: [ai/training/training.py](https://github.com/edgebr/huawei-smart-cities-wiki/blob/main/ai/training/training.py)
- CLI para treinamento: TODO
- Configs: TODO

## DETR

DETR (DEtection TRansformer) trata a detecção de objetos como um problema de predição de uma coleção (fixa) de objetos. 

![DETR](https://raw.githubusercontent.com/facebookresearch/detr/main/.github/DETR.png)

Diferentemente dos métodos tradicionais de detecção de objetos, não há âncoras ou filtragem das caixas delimitadoras via supressão não-máxima. DETR implementa uma arquitetura _transformer_ tradicional no vetor de características resultante de uma CNN. A saída, por fim, é o conjunto de predições.

- Repositório: https://github.com/facebookresearch/detr/
- CLI: TODO
- Configs: TODO

## CenterNet

![CenterNet](https://github.com/xingyizhou/CenterNet/raw/master/readme/fig2.png)

A detecção de objetos com CenterNet modela um objeto como um ponto único -- o centro de sua caixa delimitadora. As outras propriedades, como o tamanho do objeto, são então regredidas diretamente dos atributos da imagem na localização de seu centro.

- Repositório: https://github.com/xingyizhou/CenterNet
- CLI: TODO
- Configs: TODO

## Faster RCNN

![Faster RCNN](https://lilianweng.github.io/lil-log/assets/images/faster-RCNN.png)

Faster RCNN faz da categoria de detectores de dois estágios, cuja detecção de objetos acontece após uma fase de sugestão de regiões. É uma arquitetura que sucede R-CNN e Fast RCNN, cujas melhorias na performance são oriundas da evolução na sugestão das regiões de interesse.

- Repositório: TODO -- implementada aqui via https://pytorch.org/tutorials/intermediate/torchvision_tutorial.html.
- CLI: TODO
- Configs: TODO

## YOLO

Os modelos da família [YOLO](https://arxiv.org/abs/1506.02640) (You Only Look Once) são parte da categoria de detectores de um único estágio. Isso é, a detecção e classificação dos objetos é realizada em apenas uma "passada" pela rede. Outros detectores populares, também de único estágio, são SSD (usamos com TF OD) e RetinaNet.

Dentre os modelos YOLO, nós avaliamos dois: YOLOv4 e YOLOv5. O primeiro se mostrou trabalhoso para conseguirmos convergência, logo decidimos tentar o segundo, a YOLOv5. Apesar de não ser implementada pelos autores originais, tal versão se mostrou equivalente à anterior no [COCO val2017](https://cocodataset.org/). Seus diferenciais, no entanto, foram permitir uma resolução de entrada maior, dispor de diferentes tamanhos de arquiteturas, bem como prover um arcabouço de scripts à implantação do modelo, como a exportação para ONNX.

### YOLOv4

- Repositório: https://github.com/Tianxiaomo/pytorch-YOLOv4
- CLI: TODO
- Configs: TODO

### YOLOv5

- Repositório: https://github.com/ultralytics/yolov5
- CLI:
  - Treinamento: ...
  - Exportação: ...
- Configs: TODO