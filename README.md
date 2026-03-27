# Bean Leaf Disease Classification using CNN

## Project Overview
This project implements a Convolutional Neural Network (CNN) to classify bean leaf images into three categories based on visual patterns. The model learns discriminative features from leaf images to identify plant health conditions accurately.

## Objective
To build a deep learning model capable of performing multi-class image classification with strong generalization performance.

## Dataset Structure

The dataset is organized as:

dataset/
│
├── train/
│   ├── angular_leaf_spot/
│   ├── bean_rust/
│   └── healthy/
│
├── validation/
│   ├── angular_leaf_spot/
│   ├── bean_rust/
│   └── healthy/
│
└── test/
    ├── angular_leaf_spot/
    ├── bean_rust/
    └── healthy/

Classes:
- angular_leaf_spot
- bean_rust
- healthy

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib

## Model Architecture
- 3 Convolutional Layers
- MaxPooling Layers
- Dropout Regularization
- Dense Hidden Layer
- Softmax Output Layer (3 classes)

Total Parameters: 25.7 Million

## Training Techniques
- Image Rescaling
- Data Augmentation
- Adam Optimizer
- Early Stopping
- Model Checkpointing

## Model Performance
- Best Validation Accuracy: 78.2%
- Test Accuracy: 78.12%

The model shows stable training behavior with minimal overfitting and reasonable generalization capability.

## Future Improvements
- Apply Transfer Learning (MobileNet / ResNet)
- Perform Hyperparameter Tuning
- Add Confusion Matrix & Classification Report
- Increase Dataset Size

## Conclusion
The CNN model successfully classifies bean leaf images into three categories with ~78% accuracy. Performance can be further improved using advanced architectures and larger datasets.