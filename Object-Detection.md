## TensorFlow Object Detection API
Tensorflow's Object Detection [API](https://github.com/tensorflow/models/tree/master/research/object_detection) has several pre-trained models such as `efficientnet` and `ssd_mobilenet_v2_fpnlite`.

- We use the TF2 version, whose installation step-by-step can be found [here](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/tf2.md).
- Pre-trained models can be found [here](https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/tf2_detection_zoo.md).
- Our training script: [ai/training/tfod/main.py](https://github.com/edgebr/huawei-smart-cities-wiki/blob/main/ai/training/tfod/main.py).
- CLI for training: `python main.py.`


### Configuration

- `tfod/config.py`

```python
...
TRAIN_IMAGES_DIR = "../data/raw/Images/"
TRAIN_ANNOTS_DIR = "../data/raw/Annotations/"

ANNOTATION_PATTERN = "xywh"  # YOLO format

HAS_TEST_FOLDER = False
TEST_IMAGES_DIR = TRAIN_IMAGES_DIR
TEST_ANNOTS_DIR = TRAIN_ANNOTS_DIR
LABELMAP_PATH = "labelmap.pbtxt"
...
PRETRAINED_MODEL = "models/ssd_mobilenet_v2_fpnlite_320x320_coco17_tpu-8"

CONFIG_PATH = os.path.join(PRETRAINED_MODEL, "pipeline.config")
CKPT_PATH = os.path.join(PRETRAINED_MODEL, "checkpoint")
SUMMARY_PATH = f"{PRETRAINED_MODEL}/results"
...
```

Please check `config.py` for more fine-tuning settings.

- `labelmap.pbtxt`

```pbtxt
item {
    id: 1
    name: 'person'
}

item {
    id: 2
    name: 'gun'
}

item {
    id: 3
    name: 'helmet'
}
```

- `params.txt`

```
0.01;0.5
```

We can change `learning_rate` and `confidence_threshold` online, meaning, while training.


## DETR

DETR (DEtection TRanformer) treats object detection as a problem of predicting a (fixed) collection of objects.

![DETR](https://raw.githubusercontent.com/facebookresearch/detr/main/.github/DETR.png)

Unlike traditional object detection methods, there are no anchors or filtering of bounding boxes via non-maximum suppression. DETR implements a traditional _transformer_ architecture in the resulting feature vector of a CNN. The output, finally, is the prediction set.

- Repository: https://github.com/facebookresearch/detr/
- Pre-trained model: https://dl.fbaipublicfiles.com/detr/detr-r50-e632da11.pth
- Our training script: [ai/training/detr/main.py](https://github.com/edgebr/huawei-smart-cities-wiki/blob/main/ai/training/detr/main.py)
- CLI -- training from scratch: `python main.py --dataset_file hsc --coco_path ../data/yolo --epochs 300 --lr=1e-4 --batch_size=1 --num_workers=4 --output_dir="outputs" --num_queries 30`
- CLI -- fine tuning: `python main.py --dataset_file hsc --coco_path ../data/yolo --epochs 300 --lr=1e-4 --batch_size=1 --num_workers=4 --output_dir="outputs" --resume="detr-r50-e632da11.pth`

### Configuration

- `datasets/__init__.py`

```python
def build_dataset(image_set, args):
    ...
    if args.dataset_file == 'hsc':
        return build_hsc(image_set, args)
    ...
```

- `datasets/coco.py`

```python
def build_hsc(image_set, args):
   ...
   return dataset
...
```

## CenterNet

![CenterNet](https://github.com/xingyizhou/CenterNet/raw/master/readme/fig2.png)

Object detection with CenterNet models an object as a single point -- the center of its bounding box. Other properties, such as the object's size, are then regressed directly from the image's attributes at its central location.

- Repository: https://github.com/xingyizhou/CenterNet
- Training script: [ai/training/CenterNet/src/main.py](https://github.com/edgebr/huawei-smart-cities-wiki/blob/main/ai/training/CenterNet/src/main.py)
- CLI: `python main.py ctdet --exp_id hsc --dataset hsc --batch_size 1 --lr 1.25e-4 --gpus 0 --debug 5 --val_intervals 1 --center_thresh 0.5 --scores_thresh 0.5`

### Configuration

See [HSC dataset](https://github.com/edgebr/huawei-smart-cities-wiki/blob/main/ai/training/CenterNet/src/lib/data/dataset/hsc.py).

## Faster RCNN

![Faster RCNN](https://lilianweng.github.io/lil-log/assets/images/faster-RCNN.png)

Faster RCNN comprises two-stage detectors, whose object detection happens after a region suggestion phase. It is an architecture that succeeds R-CNN and Fast RCNN, whose performance improvements come from the evolution in the suggestion of the regions of interest.

- Repository: TODO -- implementada aqui via https://pytorch.org/tutorials/intermediate/torchvision_tutorial.html.
- CLI: `python train.py --dataset hsc --bs 2 --epochs 1`

# Configuration

See scripts in [ai/training/frcnn](https://github.com/edgebr/huawei-smart-cities-wiki/tree/main/ai/training/frcnn).

## YOLO
Models in the [YOLO](https://arxiv.org/abs/1506.02640) (You Only Look Once) family are part of the single-stage detector category. Meaning its detection and classification of objects is performed in just one "pass" through the network. Other popular detectors, also single-stage, are SSD (we used with TF OD) and RetinaNet.

Among the YOLO models, we evaluated two: YOLOv4 and YOLOv5. The first proved difficult to achieve convergence, so we decided to try the second, YOLOv5. Despite the original authors' not implementing it, this version proved to be equivalent to the previous one in [COCO val2017](https://cocodataset.org/). However, its differentials were allowing a higher input resolution, having different sizes of architectures, and providing a script framework for the model's implementation, such as the export to ONNX.

### YOLOv4

- Repository: https://github.com/Tianxiaomo/pytorch-YOLOv4

### YOLOv5

![YOLOv5](https://user-images.githubusercontent.com/14156500/147524848-5347f6c1-58f5-49a4-8a1b-cdc9533ab327.png)
-- Source: https://github.com/ultralytics/yolov5/issues/280#issuecomment-1001850116

- Repository: https://github.com/ultralytics/yolov5
- CLI:
  - Training: `python train.py --img 384 --batch 8 --epochs 100 --data ../data/hsc.yaml --weights yolov5x.pt --project hsc --name v1_yolov5x`

### Configuration

Check [hsc.yml](https://github.com/edgebr/huawei-smart-cities-wiki/blob/main/ai/training/data/hsc.yaml) and [YOLOv5 documentation](https://github.com/ultralytics/yolov5/wiki/Train-Custom-Data).