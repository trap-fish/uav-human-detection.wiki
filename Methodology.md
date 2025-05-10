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
