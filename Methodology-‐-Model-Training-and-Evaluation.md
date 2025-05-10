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

#### RT-DETRv2
RT-DETRv2 achieved reasonable validation results on VisDroneDET-2019 (not tested on the human only version), as seen below:
```
IoU metric: bbox
 Average Precision  (AP) @[ IoU=0.50:0.95 | area=   all | maxDets=100 ] = 0.272
 Average Precision  (AP) @[ IoU=0.50      | area=   all | maxDets=100 ] = 0.462
 Average Precision  (AP) @[ IoU=0.75      | area=   all | maxDets=100 ] = 0.271
 Average Precision  (AP) @[ IoU=0.50:0.95 | area= small | maxDets=100 ] = 0.182
 Average Precision  (AP) @[ IoU=0.50:0.95 | area=medium | maxDets=100 ] = 0.380
 Average Precision  (AP) @[ IoU=0.50:0.95 | area= large | maxDets=100 ] = 0.485
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets=  1 ] = 0.113
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets= 10 ] = 0.323
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=   all | maxDets=100 ] = 0.431
 Average Recall     (AR) @[ IoU=0.50:0.95 | area= small | maxDets=100 ] = 0.340
 Average Recall     (AR) @[ IoU=0.50:0.95 | area=medium | maxDets=100 ] = 0.561
 Average Recall     (AR) @[ IoU=0.50:0.95 | area= large | maxDets=100 ] = 0.699
 Average Recall     (AR) @[ IoU=0.50      | area=   all | maxDets=100 ] = 0.710
 Average Recall     (AR) @[ IoU=0.75      | area=   all | maxDets=100 ] = 0.437
```
Despite promising results with RTDETRv2, it was decided not to proceed with this model namely due to more promising results on small objects observed with the YOLO series. Additionally, conversion a format deployable on Hailo’s NPU would have resulted in considerable extra effort since this model is not currently supported in Hailo’s Model Zoo. The later point should not be of huge concern, since it is certainly an achievable task. However, since these results were only obtained less than few months before submission of the report, it would have taken substantial amount of time to fully understand the RT-DETR architecture to the degree of parsing, optimizing and compiling this for a Hailo device. As such, it was decided to end the experimental phase with RT-DETR at this point with the intention to resume this at a later point.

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


#### Deployment
A pivotal part of this project was the creation of a device capable of assisting search and rescue operations; as such for aid groups, charities and other non-governmental organisations to utilize such hardware, the cost would need to be as low as possible. This was one of the key reasons for selecting a Raspberry Pi 5 Model B+ for the target device. While Hailo’s Hailo8-L Neural Processor was an obvious choice for the accelerator given the cost and speed benefits.
Two model formats were selected for deployment, OpenVino, which can run on the PI’s ARM CPU and Hailo Executable File, which is needed for the NPU. 

As such, following training, all models were exported using the following command for openVino:

```
model.export(format='openvino', int8=True, imgsz=imgsz, data=data_path, batch=1, device='cpu')
```

`int8` was for quantization to an 8-bit integer format, which was needed for a fair comparison with the .HEF models that required quantization to int8 in order to run on the NPU device. Likewise, a batch size of one was selected since this was the expected input to the model from a video stream once it was ready for real world deployment.
Exporting to ONNX format followed a similar approach, but without the need to quantize. The ONNX model could then be inspected using [netron.app]( https://netron.app/) to identify end nodes needed for parsing; followed by optimisation of the model (which included quantization to int8) before finally compiling it HEF format. This is detailed in the flowchart below from the Hailo Data Flow Compiler documentation:

![hailo-build](https://github.com/user-attachments/assets/2b740769-533d-4f09-a59d-57e40ad28c4d)

##### Hailo Software Suite
The Hailo Software Suite was used to parse ONNX models, then optimize and compile. Two methods exist for this, which include the Data Flow Compiler and [Hailo Model Zoo]( https://github.com/hailo-ai/hailo_model_zoo). Hailo Model Zoo is more user friendly in regards to setup and use, however using customized models can be tricker. Therefore the Data Flow Compiler approach was taken. The recommended way to setup the DFC was using [Hailo AI’s Software Suite (Hailo-AI SW)]( https://hailo.ai/products/hailo-software/hailo-ai-software-suite/), version 2025.1 was used for this project. This was setup using a Docker Container on an intel based Ubuntu 20.04 machine.

Within the Hailo-AI SW container, there were a range of tutorials in the form of Jupyter notebooks – in the end these notebooks were adapted for the YOLOv11 and YOLOv5 models used and can be found in the code base.

The parsing step involved identifying end nodes, for example this code was used for the YOLOv11n-P2 model:
```
runner = ClientRunner(hw_arch=chosen_hw_arch)
hn, npz = runner.translate_onnx_model(
    onnx_path,
    onnx_model_name,
    start_node_names=["/model.0/conv/Conv"],
    end_node_names=["/model.21/cv2.0/cv2.0.2/Conv", 
                   "/model.21/cv3.0/cv3.0.2/Conv",
                   "/model.21/cv2.1/cv2.1.2/Conv",
                   "/model.21/cv3.1/cv3.1.2/Conv",
                   "/model.21/cv2.2/cv2.2.2/Conv",
                   "/model.21/cv3.2/cv3.2.2/Conv"],
    net_input_shapes={"/model.0/conv/Conv": [1, 3, 640, 640]},
)
```
During optimization, the following example was used for the YOLOv11n-P2
```
alls =  """
normalization1 = normalization([0.0, 0.0, 0.0], [255.0, 255.0, 255.0])
change_output_activation(conv44, sigmoid)
change_output_activation(conv55, sigmoid)
change_output_activation(conv65, sigmoid)
model_optimization_config(calibration, batch_size=16, calibset_size=64)
nms_postprocess("/local/shared_with_docker/visdrone/postprocess_config/yolov11p2_nms_config_visdrone.json", meta_arch=yolov8, engine=cpu)
allocator_param(width_splitter_defuse=disabled)
 """
```

These output layers were again identified by inspecting the HAR file (which is the parsed model) and finding the output nodes which will have been renamed (for example to conv44). These same output nodes were added to the [NMS configuration files]( https://github.com/hailo-ai/hailo_model_zoo/blob/master/hailo_model_zoo/cfg/postprocess_config/yolov8n_nms_config.json) which need to be adapted for these customized models. Similarly, the NMS thresholds were also adjusted since this was still in the evaluation phase, with an NMS score and IOU threshold of $0.001$ and $0.6$ respectively. The NMS configs can be found in the repo, for example, [YOLOv11-P2 is here]( https://github.com/trap-fish/uav-human-detection/blob/main/hailo-ai/shared_with_docker/visdrone/postprocess_config/yolov11p2_nms_config_visdrone.json)
The DFC configurations provided would then handle quantization, which required a calibration dataset and a dataset for post-quantization finetuning. The VisDrone-Humans training dataset was provided for both, with the calibration data being a 256 image subset, while 3000 images were used for finetuning.
Before compiling, the quantized HAR was evaluated using Faster COCO Eval on the validation dataset and when completed, compiled to HEF by simply using:
```
runner = ClientRunner(har=quant_model_har_path, hw_arch=chosen_hw_arch)
hef_model_name = quant_model_har_path.replace(".har", ".hef")
print(f"compiling har model to {quant_model_har_path}\nto {hef_model_name}\nhardware arch: {chosen_hw_arch}")
hef = runner.compile()
```

##### Raspberry Pi
All OpenVINO and HEF models were then transferred to the Raspberry Pi’s storage system. At this point, [Hailo Runtime (HailoRT)]( https://github.com/hailo-ai/hailort) was installed onto the device at which point the ‘HRT’ tutorials from the Hailo Tutorial library were followed and later adapted for the compiled HEF models.
The following dependencies were used for Hailo runtime to work
```
# Import Hailo Runtime dependencies
from hailo_platform import (
    HEF,
    ConfigureParams,
    FormatType,
    HailoSchedulingAlgorithm,
    HailoStreamInterface,
    InferVStreams,
    InputVStreamParams,
    OutputVStreamParams,
    VDevice
)
```

Inference was run with the following setup:
```
# Load the compiled HEF to Hailo device
root_path = '/home/trap-fish/uav-human-detection/hailo-ai/shared_with_docker/visdrone/models/best/hef/'
model = 'yolov11s_p2.hef'
hef_path = os.path.join(root_path, model)
hef = HEF(str(hef_path))

# Set VDevice (Virtual Device) params to disable the HailoRT service feature
params = VDevice.create_params()
params.scheduling_algorithm = HailoSchedulingAlgorithm.NONE

# Create a Hailo virtual device with the specified parameters
target = VDevice(params=params)

# Get the "network groups" (connectivity groups, aka. "different networks") information from the .hef
# Configure the device with the HEF and PCIe interface
configure_params = ConfigureParams.create_from_hef(hef=hef, interface=HailoStreamInterface.PCIe)
network_groups = target.configure(hef, configure_params)

# Select the first network group (there's only one in this case)
network_group = network_groups[0]
network_group_params = network_group.create_params()

# Create input and output virtual streams params
# These specify the format of the input and output data (in this case, 32-bit float)
input_vstreams_params = InputVStreamParams.make(network_group, format_type=FormatType.FLOAT32)
output_vstreams_params = OutputVStreamParams.make(network_group, format_type=FormatType.FLOAT32)

# Get information about the input and output virtual streams
input_vstream_info = hef.get_input_vstream_infos()[0]
output_vstream_info = hef.get_output_vstream_infos()[0]

def run_inference(vstream_params, input_data):
    network_group, input_vstreams_params, output_vstreams_params = vstream_params
    #input_data = {input_vstream_info.name: input_tensor}
    with InferVStreams(network_group, input_vstreams_params, output_vstreams_params) as infer_pipeline:
        with network_group.activate(network_group_params):
            infer_results = infer_pipeline.infer(input_data)
    return infer_results
```
Using this inference could be run using video streaming, or directly from the Raspberry Pi’s camera. However, since this above example was for evaluation, it was only used to stream the validation dataset so the compiled model could be evaluated.
During inference on OpenVINO models and the HEF models, the power consumption to the Raspberry Pi was recorded using a USB as seen below. From this, the power consumption in Watts was logged over the course of the inference session and the average was taken as the result shown in the report.

![piPowerConsumption](https://github.com/user-attachments/assets/e8dfc1a1-757b-404a-83f5-65e7acbaee8d)

Finally, all inference results were converted to COCO format for evaluation using Faster COCO Eval, from which the AP50 and AP50-95 metrics were extracted for the final report.

[1] W. Lv, Y. Zhao, Q. Chang, K. Huang, G. Wang, and Y. Liu, “RT-DETRv2: Improved Baseline with Bag-of-Freebies for Real-Time Detection Transformer,” *arXiv preprint arXiv:2407.17140*, 2024. [Online]. Available: https://arxiv.org/abs/2407.17140
[2] J. Redmon and A. Farhadi, “YOLOv3: An Incremental Improvement,” Apr. 2018, arXiv:1804.02767 [cs]. [Online]. Available: http://arxiv.org/abs/1804.02767
[3] G. Jocher and J. Qiu, “Ultralytics yolo11,” 2024. [Online]. Available: https://github.com/ultralytics/ultralytics
[4] MiXaiLL76, “Faster-COCO-Eval: Faster interpretation of the original cocoeval,” 2024.


[1] W. Lv, Y. Zhao, Q. Chang, K. Huang, G. Wang, and Y. Liu, “RT-DETRv2: Improved Baseline with Bag-of-Freebies for Real-Time Detection Transformer,” *arXiv preprint arXiv:2407.17140*, 2024. [Online]. Available: https://arxiv.org/abs/2407.17140

[2] J. Redmon and A. Farhadi, “YOLOv3: An Incremental Improvement,” Apr. 2018, arXiv:1804.02767 [cs]. [Online]. Available: http://arxiv.org/abs/1804.02767

[3] G. Jocher and J. Qiu, “Ultralytics yolo11,” 2024. [Online]. Available: https://github.com/ultralytics/ultralytics

[4] MiXaiLL76, “Faster-COCO-Eval: Faster interpretation of the original cocoeval,” 2024.
