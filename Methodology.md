### Summary

While the overall aim of this project was to develop a UAV capable of assisting Search and Rescue operations through an ability to detect humans from an aerial vantage point, and alert a base station through a communication network such as LoRA, which could be utilized in the event of damage to standard cellular communications. 

Scope of the project was later reverted to focus mainly on the computer vision element. This was partially out of personal interest to explore the object detection component in more depth and partially due to time constraints towards the end of the project.

A simplified workflow of the methodology used is shown in the figure below. In essence,
1.  Datasets were searched and collected, processed to meet the task's specific requirements (such as editing annotations or classes). 
2. Based on current literature, models were tested on these datasets, and this process between finding data and testing on a model (and vice versa) continued throughout the early stages of the research as new developments were made. 
3. A finalised dataset and set of models were identified from this process which were then trained using hyperparameters settings found at the second stage
4. Model was compiled for deployment on the Raspberry Pi and its attached NPU - these formats were OpenVino and Hailo's HEF respectively


![workflow](https://github.com/user-attachments/assets/2a9eae25-1a87-46b1-8503-2f7183cbb3a7)

When the models were deployed, further analysis was then conducted to investigate inference speed, accuracy after quantization and power consumption.

A summary of the platforms and frameworks used as follows:

* Training
  * [Ultralytics](https://github.com/ultralytics/ultralytics) - model training
  * [RT-DETR Repo](https://github.com/lyuwenyu/RT-DETR) - for RT-DETR model training
  * [Albumentations](https://albumentations.ai/) - data augmentation
* Evaluation
  * [Faster COCO Eval](https://github.com/MiXaiLL76/faster_coco_eval) - Primary evaluation tool
  * Ultralytics - secondary tool, only YOLO models. Bug noticed later in hte project the required manual fixes on each update so was then abandoned entirely
* Model Compilation
  * Ultralytics - for export to ONNX and openVINO
  * [Hailo Software Suite](https://hailo.ai/products/hailo-software/hailo-ai-software-suite/) - installed within Docker container
    * Data Flow Compiler - for parsing ONNX --> HAR --> quantization of HAR model --> Compile to HEF
* Deployment
  * [Hailo Runtime](https://github.com/hailo-ai/hailort) - to run HEF models on Raspberry Pi OS
  * [openVINO Runtime](https://docs.openvino.ai/2025/get-started/install-openvino/install-openvino-linux.html)- for running openVINO models on Raspberry 


