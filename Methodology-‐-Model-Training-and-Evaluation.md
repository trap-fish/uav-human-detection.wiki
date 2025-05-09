As mentioned in the [dataset](https://github.com/trap-fish/uav-human-detection/wiki/Methodology-%E2%80%90-Data) section, there were several experiments on various datasets. This section regards the experimenting phase following selection of the VisDroneHumans dataset at the sole dataset for this project.

### Model Selection
Three models were identified for experiementation based on recent literature, these were RT-DETR [1] and several of the YOLO series models [2].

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

However, despite these results

[1] W. Lv, Y. Zhao, Q. Chang, K. Huang, G. Wang, and Y. Liu, “RT-DETRv2: Improved Baseline with Bag-of-Freebies for Real-Time Detection Transformer,” *arXiv preprint arXiv:2407.17140*, 2024. [Online]. Available: https://arxiv.org/abs/2407.17140

[2] J. Redmon and A. Farhadi, “YOLOv3: An Incremental Improvement,” Apr. 2018, arXiv:1804.02767 [cs]. [Online]. Available: http://arxiv.org/abs/1804.02767