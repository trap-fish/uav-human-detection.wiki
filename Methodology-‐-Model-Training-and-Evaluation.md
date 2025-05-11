As mentioned in the [dataset](https://github.com/trap-fish/uav-human-detection/wiki/Methodology-%E2%80%90-Data) section, there were several experiments on various datasets. This section regards the experimenting phase following selection of the VisDroneHumans dataset at the sole dataset for this project.

### Model Selection
Three models were identified for experimentation based on recent literature, these were RT-DETR [1] and several of the YOLO series models [2].
#### YOLO Series
You Only Look Once model series, as discussed in [the background section]( https://github.com/trap-fish/uav-human-detection/wiki/Introduction#background---object-detection) are a popular choice of models for real-time object detection. There are a multitude of versions now available for use online, with the YOLOv3 often seen as a key model in the development with the introduction of anchor boxes. With YOLOv11 by Ultralytics [3], which introduces an anchor-free approach to object detection, it was decided to select one anchor based and one anchor free model. YOLOv5 was selected as the anchor-based model, while YOLOv11 was selected as the anchor free one. 
Both models were trained in the Ultralytics framework, which allows for convenient editing of model architecture through YAML file configurations. This made it ideal for making changes such as the addition of the P2 detection head.
An example file can be seen [in the YOLOv5n-P2]( https://github.com/trap-fish/uav-human-detection/blob/main/models/yolov5n-p2.yaml). The depth and width of the model refer to the multipliers which control the number of layers and the number of filters/channels – these multipliers are what define the nano, small, medium etc naming conventions commonly used in CNN models.
```
depth_multiple: 0.33  # model depth multiple
width_multiple: 0.25  # layer channel multiple
anchors: 3  # AutoAnchor evolves 3 anchors per P output layer
```
In the file linked above, the backbone has 7 layers, with the final layer representing the Spatial Pyramid Pooling module which is applied to the P4 layer – in the original model this was applied to P5, adding an extra layer to the backbone. Similar changes were made to the head.
```
# Backbone (lightweight, SPPF on P4)
backbone:
  [
    [-1, 1, Conv, [64, 6, 2, 2]],     # 0 - P1/2
    [-1, 1, Conv, [128, 3, 2]],       # 1 - P2/4
    [-1, 3, C3, [128]],               # 2
    [-1, 1, Conv, [256, 3, 2]],       # 3 - P3/8
    [-1, 6, C3, [256]],               # 4
    [-1, 1, Conv, [512, 3, 2]],       # 5 - P4/16
    [-1, 9, C3, [512]],               # 6
    [-1, 1, SPPF, [512, 5]],          # 7 - SPPF applied directly to P4
  ]
```
Models were amended in similar fashion for both the YOLOv5 and YOLOv11, creating the following list of models:
| model            | params | flops |
|------------------|--------|-------|
| YOLOv5n          | 1.8    | 4.1   |
| YOLOv5n-P2       | 0.5    | 3.9   |
| YOLOv5n-P2-Ghost | 0.3    | 2.2   |
| YOLOv5s          | 7.0    | 15.8  |
| YOLOv5s-P2       | 2.1    | 14.4  |
| YOLOv5s-P2-Ghost | 1.0    | 7.4   |
| YOLOv5l-P2       | 15.0   | 96.8  |
| YOLOv5l-P2P5     | 47.0   | 123.5 |
| YOLOv11n         | 2.6    | 6.3   |
| YOLOv11n-P2      | 0.9    | 8.9   |
| YOLOv11s         | 9.4    | 21.3  |
| YOLOv11s-P2      | 2.8    | 23.1  |

Where P2 refers to the removal of the P5 head and addition of P2, and Ghost refers to the replacement of the C2F convolutional layers in the backbone with Ghost Conv. Modules.

##### YOLOV5 Anchors
In the YAML snippet above, there is mention of the model having 3 Anchors per P-detection head. For all anchor box based models, these anchors generally need to be predefined based on the datasets and problem they are trying to solve for. Since this was a small object dataset, the default anchors were generally too large and therefore new anchors were needed. Within Ultralytics, this issue will automatically be detected and a new set of anchor boxes are generated automatically using k-means clustering (clustering is often used to generate the anchor boxes). However, later, the Hailo platform required these same settings for its NMS configuration. Therefore the anchors were extracted using PyTorch as below, and later used in the [NMS Config file such as this one](https://github.com/trap-fish/uav-human-detection/blob/main/hailo-ai/shared_with_docker/visdrone/postprocess_config/yolov11p2_nms_config_visdrone.json).
```
model = 'yolov5v0_exp11_export/weights/best.pt'
modelpath = os.path.join(root, model)
m = torch.load(modelpath)["model"]
detect = list(m.children())[0][-1]
print(detect.anchor_grid)
```


#### RT-DETRv2
RT-DETRv2 achieved good validation results on VisDrone-Humans dataset, with AP50 and AP50-95 values of 0.56 and 0.25 respectively, as seen below:
```
Averaged stats: 
Accumulating evaluation results...
COCOeval_opt.accumulate() finished...
DONE (t=0.11s).
IoU metric: bbox
 Average Precision  (AP) @[ IoU=0.50:0.95 | area=   all | maxDets=100 ] = 0.246
 Average Precision  (AP) @[ IoU=0.50      | area=   all | maxDets=100 ] = 0.552
 Average Precision  (AP) @[ IoU=0.75      | area=   all | maxDets=100 ] = 0.178
 Average Precision  (AP) @[ IoU=0.50:0.95 | area= small | maxDets=100 ] = 0.224
 Average Precision  (AP) @[ IoU=0.50:0.95 | area=medium | maxDets=100 ] = 0.408
 Average Precision  (AP) @[ IoU=0.50:0.95 | area= large | maxDets=100 ] = 0.504
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets=  1 ] = 0.039
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets= 10 ] = 0.218
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets=100 ] = 0.392
 Average Recall     (AR) @[ IoU=0.50:0.95 | area= small | maxDets=100 ] = 0.371
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=medium | maxDets=100 ] = 0.551
 Average Recall     (AR) @[ IoU=0.50:0.95 | area= large | maxDets=100 ] = 0.728
 Average Recall     (AR) @[ IoU=0.50      | area=   all | maxDets=100 ] = 0.775
 Average Recall     (AR) @[ IoU=0.75      | area=   all | maxDets=100 ] = 0.349

```
Despite promising results with RTDETRv2, it was decided not to proceed with this model namely due to more promising results on small objects observed with the YOLO series vs parameter count (RT-DETR with ResNET-18 backbone was over 20M parameters). Additionally, conversion a format deployable on Hailo’s NPU would have resulted in considerable extra effort since this model is not currently supported in Hailo’s Model Zoo. The later point should not be of huge concern, since it is certainly an achievable task. However, since these results were only obtained less than few months before submission of the report, it would have taken substantial amount of time to fully understand the RT-DETR architecture to the degree of parsing, optimizing and compiling this for a Hailo device. As such, it was decided to end the experimental phase with RT-DETR at this point with the intention to resume this at a later point.

### Training
Models were trained using the Ultralytics framework. Due to the various models that were trained, and the different hyperparameter settings used, a training script was employed to automate the training and compile the results, for example, a snippet of the settings:

```
# 10 for backbone (9 for rtdetr), 23 for yolo5, 22 for yolo11, 28 for 11p2, 27 rtdet
freeze = [10, 23]
experiments = [
    {"optimizer": "SGD", "lr": 0.01, "freeze": None, "cos_lr": True},
    {"optimizer": "SGD", "lr": 0.01, "freeze": freeze[0], "cos_lr": True},
    {"optimizer": "SGD", "lr": 0.01, "freeze": freeze[1], "cos_lr": True}, 
    {"optimizer": "SGD", "lr": 0.01, "freeze": None, "cos_lr": False},
    {"optimizer": "SGD", "lr": 0.001, "freeze": None, "cos_lr": False},
    {"optimizer": "SGD", "lr": 0.0005, "freeze": None, "cos_lr": False},
    {"optimizer": "SGD", "lr": 0.01, "freeze": freeze[0], "cos_lr": False},
    {"optimizer": "SGD", "lr": 0.01, "freeze": freeze[1], "cos_lr": False},
    {"optimizer": "SGD", "lr": 0.001, "freeze": freeze[0], "cos_lr": False},
    {"optimizer": "SGD", "lr": 0.0005, "freeze": freeze[0], "cos_lr": False},
]

# Paths and parameters
EPOCHS = 150  # Number of training epochs
BATCH_SZ = 16
PATIENCE = 15
IMGSZ = 640  # Image size for training
SINGLE_CLS = True
DEGREES=45        
SCALE=0.9
SHEAR=0 # 2
PERSPECTIVE=0.0005
MOSAIC=0.5
MIXUP=0.5
```

Which were used in the training run:

```
            # Train the model
            model.train(
                data=data_path,
                batch=BATCH_SZ,
                epochs=EPOCHS,
                imgsz=IMGSZ,
                optimizer=exp["optimizer"],
                lr0=exp["lr"],
                patience=PATIENCE,
                project=results_dir,
                name=exp_name,
                freeze=exp["freeze"],
                cos_lr=exp["cos_lr"],
                augment=True,
                single_cls=SINGLE_CLS,
                degrees=DEGREES,
                scale=SCALE,
                shear=SHEAR,
                perspective=PERSPECTIVE,
                mosaic=MOSAIC,
                mixup=MIXUP
            )
```

Training for outside the Ultralytics framework typically involved cloning of the model’s repo and following the setup instructions, as was the case of RT-DETR, which required the dataset to be converted to COCO format and some simple configuration changes as follows:

```
__include__: [
  '../dataset/visdrone_detection.yml',
  '../runtime.yml',
  './include/dataloader.yml',
  './include/optimizer.yml',
  './include/rtdetrv2_r50vd.yml',
]
output_dir: ./output/rtdetrv2_r18vd_120e_visdrone
```

Which then allowed the model to be trained using CLI
As mentioned above, it had been decided that due to both time and resource (RT-DETR models had much longer training times and pushed limits on the 16GB GPU), the YOLO models were selected for the main experimental phase.
All models were trained using the same hyperparameters and evaluated on the validation dataset. For fairness, all models taken forward for deployment were to have the same training settings, with the following chosen based on the hyperparameter tuning mentioned above:
| Epochs | Batch Size | Patience | Optimizer | COS lr | hsv_h | hsv_s | hsv_v | translate | scale | fliplr | mosaic | mixup |
|--------|------------|----------|-----------|--------|-------|-------|-------|-----------|-------|--------|--------|-------|
| 150    | 16         | 20       | SDG       | True   | 0.015 | 0.7   | 0.4   | 0.1       | 0.5   | 0.5    | 1      | 0     

### Evaluation
Models were evaluated at first using the inbuilt Ultralytics functions for evaluation, producing the mAP50 and mAP50-95 metrics. However, due to a bug in the Ultralytics framework, which interpolated the PR curve if it zeroed out, an alternative was chosen in Faster COCO Eval [4]. This would have been required later anyway to evaluate the Hailo models. The metric definitions remained the same, but with more accurate calculations for the average precision, the mathematical definitions for this are in the report.
There were additional models, such as YOLOv5-L, YOLOv8n, RTDETR-L (Ultralytics implementation) among others, but based on a combination of slow training times, poor performance or at least no clear gains in performance compared to the v5 or v11 models selected, these were filtered out after evaluation. With the final models selected for deployment listed above.

[1] W. Lv, Y. Zhao, Q. Chang, K. Huang, G. Wang, and Y. Liu, “RT-DETRv2: Improved Baseline with Bag-of-Freebies for Real-Time Detection Transformer,” *arXiv preprint arXiv:2407.17140*, 2024. [Online]. Available: https://arxiv.org/abs/2407.17140

[2] J. Redmon and A. Farhadi, “YOLOv3: An Incremental Improvement,” Apr. 2018, arXiv:1804.02767 [cs]. [Online]. Available: http://arxiv.org/abs/1804.02767

[3] G. Jocher and J. Qiu, “Ultralytics yolo11,” 2024. [Online]. Available: https://github.com/ultralytics/ultralytics

[4] MiXaiLL76, “Faster-COCO-Eval: Faster interpretation of the original cocoeval,” 2024.
