### Dataset Collection and Processing
[VisDrone is a dataset](https://github.com/VisDrone/VisDrone-Dataset) developed as part of a challenge to
promote research into UAV based object tracking and detec-
tion [1] and aimed to be a benchmarking dataset for UAV
research. As such, the VisDrone2019-DET (for detection)
dataset was used. This dataset consists of 10 different classes,
mainly from an urban setting, such as car, pedestrian etc.
However, since the goal of this work was human detection,
the annotations files were amended to include only humans,
leaving just the ’person’ and ’pedestrian’ classes. Distinction
between these for training was irrelevant because all models
were trained on a single class setting.
In the original dataset, nearly 10% of the objects have an
annotated bounding box areas less than 3 pixels squared [13],
this increased to 18% after images were resized and with the
larger object annotations such as buses, cars etc were removed.
As shown in Table 1, there is a large concentration of objects
towards the bottom left of the image, highlighting the large
number of excessively small objects.
The images in the dataset had a maximum resolution of
2000x1500 pixels, which were then scaled to 640x640 for
both training and evaluation, this was done with letter-boxing
to ensure aspect ratio was preserved. I shows the differences
in totals (across train, test and validation datasets) for image
counts and annotation metics. It is worth noting in the original
dataset, the ’person’ class (e.g. person on a motorcycle) is
defined differently to ’pedestrian’ (e.g. person walking on
footpath). These two classes were merged ahead of training
since there was no need to differentiate for SAR applications.


[1] P. Zhu, L. Wen, D. Du, X. Bian, H. Fan, Q. Hu, and H. Ling, “Detection
and Tracking Meet Drones Challenge,” Oct. 2021, arXiv:2001.06303
[cs]. [Online]. Available: http://arxiv.org/abs/2001.06303