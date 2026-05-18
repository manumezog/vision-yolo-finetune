# YOLO Fine-Tuning and Real-Time Verification

This repository contains two Jupyter notebooks for training and testing a YOLO (You Only Look Once) object detection workflow using video frame datasets.

## Files

- `RobotConveyorPickTraining.ipynb`
  - A notebook for fine-tuning a YOLOv8 Nano model on a custom dataset.
  - It includes dataset preparation steps, YAML configuration updates, splitting data into training/validation/test subsets, and training invocation using `ultralytics`.
  - This notebook is designed for a dataset derived from video frames and labels, showing how to prepare data and start the training process.

- `RobotConveyorPickRealTime.ipynb`
  - A notebook for running real-time YOLO inference on a live video stream.
  - It loads a pre-trained YOLO model, captures frames from a camera, performs detection, and displays annotated video with bounding boxes.
  - This notebook is intended to verify how the trained model performs in a live stream after training.

## Notes

- No API keys or sensitive information are included in these notebooks.
- The notebooks use `ultralytics` and `opencv-python` for YOLO inference and video capture.
- Adjust camera index values as needed for your hardware.
