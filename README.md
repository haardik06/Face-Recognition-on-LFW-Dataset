# Face Recognition using MobileNetV2 on the LFW Dataset

This project implements a face recognition system using Deep Learning and Transfer Learning.

A MobileNetV2 model pretrained on ImageNet is fine-tuned to recognize multiple individuals from the Labeled Faces in the Wild (LFW) dataset.

The project includes complete data preprocessing, visualization, training, evaluation, and prediction in a Jupyter Notebook.

## Features

- Automatic LFW dataset download using KaggleHub
- Image preprocessing and normalization
- Label encoding
- Train-test split
- MobileNetV2 Transfer Learning
- Early Stopping
- ReduceLROnPlateau
- Model Checkpointing
- Accuracy and Loss Visualization
- Confusion Matrix
- Classification Report
- Random Face Prediction
- Saved trained model

## Tech Stack

- Python
- TensorFlow / Keras
- MobileNetV2
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- KaggleHub
- Jupyter Notebook

## Results

- Number of Classes: 62
- Image Size: 96×96
- Training Images: 2418
- Testing Images: 605
- Best Validation Accuracy: 77.24%

![alt text](image.png)

## Training Performance

![Training History](images/training_history.png)

## Confusion Matrix

![Confusion Matrix](images/confusion_matrix.png)

## Sample Predictions

![Sample Predictions](images/sample_predictions.png)

## Future Improvements

- Face recognition on real-time webcam input
- Face detection using MTCNN
- Face embeddings with FaceNet
- Deployment using Flask
- Streamlit Web Application
- Docker support

## Author

Hardik Verma

GitHub:
https://github.com/haardik06
