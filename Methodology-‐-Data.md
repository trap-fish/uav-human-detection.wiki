## Dataset Collection and Processing
[VisDrone is a dataset](https://github.com/VisDrone/VisDrone-Dataset) developed as part of a challenge to promote research into UAV based object tracking and detection [1] and aimed to be a benchmarking dataset for UAV research. As such, the VisDrone2019-DET (for detection) dataset was used. This dataset consists of 10 different classes, mainly from an urban setting, such as car, pedestrian etc. However, since the goal of this work was human detection, the annotations files were amended to include only humans, leaving just the ’person’ and ’pedestrian’ classes. Distinction between these for training was irrelevant because all models were trained on a single class setting. In the original dataset, nearly 10% of the objects have an annotated bounding box areas less than 3 pixels squared, this increased to 18% after images were resized and with the larger object annotations such as buses, cars etc were removed. As shown in Table 1, there is a large concentration of objects towards the bottom left of the image, highlighting the large number of excessively small objects. The images in the dataset had a maximum resolution of 2000x1500 pixels, which were then scaled to 640x640 for both training and evaluation, this was done with letterboxing to ensure aspect ratio was preserved. The table below shows the differences in totals (across train, test and validation datasets) for image counts and annotation metrics. 

It is worth noting in the original dataset, the ’person’ class (e.g. person on a motorcycle) is defined differently to ’pedestrian’ (e.g. person walking on footpath). These two classes were merged ahead of training (shown in the second plot below) since there was no need to differentiate for SAR applications.

|Attribute | Visdrone2019-DET | VisDrone-Human Only |
| -------- | ------- | ------- |
| # Images | 10,209  | 7,747   |
| Categories | 10    | 2       |
| Avg. Labels per Category | 54,200    | 80, 100
| Max. Resolution | 2000 x 1500 | 2000 x 1500 |



Analysis on the original dataset shows the following metrics:

![labels10class](https://github.com/user-attachments/assets/b31d6015-b37a-489a-af1b-1acf77036913)

For clarity, these are collected for the training dataset only. A basic explanation of these plots:
* top left - label frequency across the entire dataset 
* top right - all bounding boxes in a normalized width and height plot
* bottom left - heatmap of annotation location, normalized
* bottom right - height and width for all annotations, normalized

In comparison, the same metrics for the human only dataset that was used for training is shown below. Some points to highlight are that the normalised bounding boxes (top right) have a much high concentration of smaller boxes, with all of the larger boxes seen before, removed; top left, while the concentration of annotations fall within the $<0.1$ height and width region, the overall spread has reduced (note the axis change). These demonstrate the increased challenges regarding the smaller objects on this dataset compared to the original.

![labels1Class](https://github.com/user-attachments/assets/471142b8-ecbb-45e5-b7ad-491d37756333)


### Alternative Datasets
### HIT-UAV
This was the one and only dataset used for final experimenting and therefore the only one to make it into the report. However, there were several other datasets and clocked several days’ worth of training time on GPUs. Namely, HIT-UAV [2], which after several weeks battling poor results on the other datasets, the same experiments that were turning up 20-40% mAP50 was recording upwards of 80% mAP50 on HIT-UAV. In the end, with no thermal-IR camera for deployment in a real-world setting, it was decided to focus on the RGB images with the possibility to revisit this dataset again in future work. The confusion matrix below was the validation dataset result using just a standard YOLOv11n with a cosine learning rate.

![hit-uav-matrix](https://github.com/user-attachments/assets/5a6333f0-e23a-495a-b3f8-a7fe9bfafb22 )

As shown above, the correctly predicted annotations was 0.95, which was exceptionally high compared to the results obtained using VisDrone. The same model was also tested using a completely different an unseen dataset, NII-CU Multispectral Aerial Person Detection Dataset [6] and obtained similar results. While impressive, one issue observed with both datasets was the similarities of many images in the training datasets, for example images a small number of frames apart were included in the training dataset, resulting in much reduced data uniqueness. More concerning, such instances were found but across both training and validation datasets, which would be similar to a data leak. This is however an easy fix, regardless this dataset was not used for training. 

#### Okutama-Action
Okutama-Action [3] is a dataset specifically designed for human action recognition from UAV video footage. The authors of this dataset aimed to address several challenges in existing UAV based datasets at the time, for example abrupt camera movements and significant scale/aspect ratio changes. This dataset, being designed for action recognition, lacked the diversity required for pure detection and thus any training on this dataset alone resulted in overfitting to this dataset. However, experiments were run using a combined VisDroneHumans-Okutama dataset and obtained good results, as shown in the PR curve below on the validation dataset. The NII-CU dataset mentioned above had an RGB dataset in addition to its thermal imagary, when tested using the NII-CU RGB images, the VisDroneHumans-Okutama trained YOLOv11n model obtained an mAP50 of 88%. While these may first appear to be exceptional results, one caveat was since these are video based datasets, may frames will have high similarities. Thus, if the model is good at detecting for one particular image, there are many more images almost identical in the same test set. 

A combination of these datasets could provide a highly diverse and useful dataset for UAV purposes, though would require some further data processing to remove the images with high similarities to avoid overfitting.

![PR_curveOkutamaCombined](https://github.com/user-attachments/assets/250325e3-3889-4e12-8b3d-365559cd4be4)


#### Final Dataset
In the end, given the widespread use of VisDrone2019-DET, which many researchers use for benchmarking, and the fact it was specially designed for detection, it was decided to continue with the experimentation phase using just the VisDrone-Humans dataset (reminder, this was just VisDrone2019-DET with all non-human classes removed). 

### Data Augmentation
Data augmentation is critical for many computer vision-based tasks, which can help increase dataset size and variability. In general, augmentation will diversify the training dataset and helps increase the uniqueness of each image in the training set; this can reduce overfitting and help train a more generalized model [4]. 

In computer vision tasks, common augmentation techniques such as cropping, flipping, rotating and mosaicking images are often utilized to varying degrees. For this project, the Albumentations library [5] was used for augmentation, since this has direct integration with the Ultralytics framework. 
Various augmentation methods were tested and at varying degrees. The tables below shows an example of two different augmentation settings and the images below correspond to an example training batch for each.

| Augmentation          | Parameter | Example 1 Value | Example 2 Value | Description                                                                                                             |
|-----------------------|-----------|-------|------------|-------------------------------------------------------------------------------------------------------------------------|
| Hue Adjustment        | hsv_h     | 0.015 | 0.015      | Shifts image colors while preserving their relationships                                                                |
| Saturation Adjustment | hsv_s     | 0.7   | 0.7        | Controls image colour intensity                                                                                         |
| Brightness Adjustment | hsv_v     | 0.4   | 0.4        | Image Brightness                                                                                                        |
| Rotation              | degrees   | 0     | 45         | Rotates image by value within range specified;  Application of transform is random.                                     |
| Translation           | translate | 0.1   | 0.1        | Shifts image on x and y axis by a random fraction of the image                                                          |
| Scale                 | scale     | 0.5   | 0.9        | Resizes image by a random factor within a range
| Perspective           | perspective| 0.0  | 0.0005     | Alters persepctive along x and y axis, applying transformation makes image appear as if viewed from another angle                                                                         |
| Flip Left-Right       | flipr     | 0.5   | 0.5        | Left/right flip; mirrors the image along the x-axis                                                                     |
| Mosaic                | mosaic    | 1.0   | 0.5        | Combines 4 images into one.  Value is the probability an image will be combined with others                             |
| Mixup                 | mixup     | 0     | 0          | Blends two images into one (uses both labels). Value is probability an image will be mixed, e.g. 1.0 = all images mixed |

The two example experiment training batches (batch size 16) are shown below. 

Example experiment 1:

![augmentedtrain_batch720](https://github.com/user-attachments/assets/f364bb03-98b7-40de-9b4e-2fd2bf85aba9)

Example Experiment 2 (with increased rotation perspective and scale):

![augmentedRotationtrain_batch720](https://github.com/user-attachments/assets/1f87da86-f3a4-4598-b74a-e20c23536927)


The results on the VisDrone-Humans validation dataset, for a YOLOv11n (full precision PyTorch model), are shown in the table below. Note that in the second set of augmentation parameters, the scale factor was 0.9, which meant excessive resizing (zooming in and out), while this can help with small object detection, for the VisDrone dataset, the already high resolution images were resized to 640x640pixels, the additional scaling augmentation may have resulted in excessively small images which the models' anchor points were unable to detect due to the miniscule size. This likely reduced the overall accuracy on the VisDrone dataset. However the Rotation and Perspective parameters are likely to help with aerial datasets for UAV purposes, which perhaps might explain the improved performance of experiment 2 vs. experiment 1 when tested on the Okutama validation dataset.


| Example Experiement | Dataset         | Precision | Recall | mAP50 | mAP50-95 |
|-------------|-----------------|-----------|--------|-------|----------|
| 1           | VisDrone-Humans | 0.658    | 0.460  | 0.501 | 0.207    |
| 2           | VisDrone-Humans | 0.610     | 0.409  | 0.442 | 0.116    |
| 1           | Okutama         | 0.727     | 0.607  | 0.602 | 0.191    |
| 2           | Okutama         | 0.711     | 0.576  | 0.583 | 0.185    |


### References
[1] P. Zhu, L. Wen, D. Du, X. Bian, H. Fan, Q. Hu, and H. Ling, “Detection and Tracking Meet Drones Challenge,” Oct. 2021, arXiv:2001.06303 [cs]. [Online]. Available: http://arxiv.org/abs/2001.06303

[2] J. Suo, T. Wang, X. Zhang, H. Chen, W. Zhou, and W. Shi, ‘HIT-UAV: A high-altitude infrared thermal dataset for Unmanned Aerial Vehicle-based object detection’, Sci Data, vol. 10, no. 1, p. 227, Apr. 2023, doi: [10.1038/s41597-023-02066-6](https://doi.org/10.1038/s41597-023-02066-6).

[3] M. Barekatain et al., ‘Okutama-Action: An Aerial View Video Dataset for Concurrent Human Action Detection’, Jun. 15, 2017, arXiv: arXiv:1706.03038. Accessed: Nov. 11, 2024. [Online]. Available: http://arxiv.org/abs/1706.03038

[4] Amazon Web Services, “What is Data Augmentation? - Data Augmentation Techniques Explained - AWS,” Amazon Web Services, Inc., Jan. 01, 2025. Available: https://aws.amazon.com/what-is/data-augmentation/

[5] A. Buslaev, V. I. Iglovikov, E. Khvedchenya, A. Parinov, M. Druzhinin, and A. A. Kalinin, “Albumentations: Fast and Flexible Image Augmentations,” Information, vol. 11, no. 2, p. 125, Feb. 2020. [Online]. Available: https://www.mdpi.com/2078-2489/11/2/125

[6] Speth, S., Gonçalves, A., Rigault, B., Suzuki, S., Bouazizi, M., Matsuo, Y. & Prendinger, H. (2022) Deep Learning with RGB and Thermal Images onboard a Drone for Monitoring Operations. Journal of Field Robotics, 1- 29. https://doi.org/10.1002/rob.22082
