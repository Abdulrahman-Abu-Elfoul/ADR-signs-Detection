# ADR Hazard Sign Detection on Logistics Trucks

## Overview

This computer vision project detects hazardous-material signs and placards on logistics trucks in Aqaba, Jordan. The detector recognizes three annotation classes: ADR, ADR2, and Placard.

## Approach

- Converted JSON bounding-box annotations into YOLO-format labels and inspected the annotated images.
- Trained an Ultralytics YOLOv8m detector for 100 epochs using a 640-pixel input size.
- Evaluated the model on validation images and ran inference on still images and video.
- Used OpenCV to draw detections on video frames and export annotated footage.

## Validation Results

The validation set contained 165 images and 211 labeled objects.

| Class | Labeled objects | Precision | Recall | mAP@50 | mAP@50–95 |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Overall** | **211** | **96.3%** | **49.7%** | **54.7%** | **34.5%** |
| ADR | 39 | 90.1% | 23.3% | 29.8% | 20.6% |
| ADR2 | 2 | 99.8% | 100.0% | 99.5% | 56.7% |
| Placard | 170 | 99.2% | 25.9% | 34.8% | 26.3% |

The detector achieved high precision, while recall for ADR signs and placards remained low. ADR2 appeared in only one validation image, so its score provides limited evidence about performance on new footage.

## Running the Notebook

The notebook was developed on Kaggle. Attach the image and annotation dataset, then update the input paths in the notebook if your dataset is stored in a different location. Run the annotation preparation and training cells before running image or video inference.

## Tools

Python, Ultralytics YOLOv8, OpenCV, pandas, and Matplotlib.
