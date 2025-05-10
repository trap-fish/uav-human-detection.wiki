While this work explored some new avenues not previously investigated, namely deployment on CPU (using openVINO) of an aerial object detection model, along side a counterpart model for NPU deployment on the same device; it must be said that focusing just on YOLO based models was a limiting factor. RT-DETR was trained however due to excessive GPU consuption and long training times, this model had to be abandoned despite promising results. 

Future work should pick this up with other transformer based models

### Future Work

#### RT-DETR Series
This model performed exceptionally well for an 'out-of-the-box' model with only finetuning on the VisDrone-Humans required to achieve 56% AP50 for the smaller [RT-DETR RESNET18](https://github.com/lyuwenyu/RT-DETR/blob/main/rtdetrv2_pytorch/configs/rtdetrv2/rtdetrv2_r18vd_120e_coco.yml) version. 

With some architeture adaptions that would better suit this model for small object detection, it could be much more promising than the YOLO series models. One obstacle is the Hailo platform involves a relatively complex process to get custom models running even when there is some support or documentation. For RT-DETR as of May 2025, it doesn't appear this model has ever been deployed on the Hailo device (at least not published) nor do Hailo intend to support it. This is something I would like to investigate further however.