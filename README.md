# -Illegal-Vehicle-Horn-Detection-using-Deep-Learning-



## Overview

Urban noise pollution caused by illegal and modified vehicle horns has become a significant environmental and public health concern. Manual monitoring of such violations is time-consuming, expensive, and difficult to scale. This project presents an intelligent deep learning-based solution for the automatic classification of **legal** and **illegal** vehicle horn sounds.

The proposed system converts raw audio recordings into **Mel-Spectrograms**, allowing deep learning models to learn both temporal and frequency-domain characteristics of horn signals. Multiple state-of-the-art architectures—including **CNN, DeepCNN, CRNN, RCNN, Attention-CNN, LSTM, Transformer, and ResNet**—are trained and evaluated to identify the most effective model for horn classification.

The models are compared using different train-validation-test split ratios and evaluated through metrics such as **Accuracy, Precision, Recall, F1-Score, Confusion Matrix, ROC-AUC, and Training/Validation Loss Curves**. The objective is to develop a robust and scalable system that can support intelligent traffic monitoring, smart city infrastructure, and automated enforcement of noise pollution regulations.

This repository contains the complete implementation of the data preprocessing pipeline, feature extraction, model architectures, training scripts, evaluation framework, and performance comparison of all deep learning models used in the study.
