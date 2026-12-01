# Assignment 9

# Image Classification Using CNN and Vision Transformer (ViT)

## Aim
To perform image classification using a pre-trained Vision Transformer (ViT) model and compare its performance with a CNN model.

## Problem Statement
Perform image classification using a pre-trained Vision Transformer (ViT) model and compare its performance with a Convolutional Neural Network (CNN).

## Dataset
- **Dataset:** CIFAR-10
- **Source:** Hugging Face (`uoft-cs/cifar10`)
- **Training Images:** 8,000
- **Validation Images:** 1,000
- **Testing Images:** 1,000

### Image Classes
1. Airplane
2. Automobile
3. Bird
4. Cat
5. Deer
6. Dog
7. Frog
8. Horse
9. Ship
10. Truck

## Technologies Used
- Python
- PyTorch
- Torchvision
- Hugging Face Transformers
- Scikit-learn
- NumPy
- Matplotlib

## Implementation Steps
1. Import the required Python libraries.
2. Load the CIFAR-10 dataset from Hugging Face.
3. Select training, validation, and testing images.
4. Define the ten image classes.
5. Preprocess images for CNN by resizing them to 32 × 32 pixels.
6. Preprocess images for ViT by resizing them to 224 × 224 pixels.
7. Create datasets and data loaders.
8. Design a CNN model using convolutional layers, ReLU, max-pooling, and a fully connected layer.
9. Load the pre-trained ViT model `google/vit-base-patch16-224`.
10. Modify its classification head to predict ten classes.
11. Freeze the pre-trained ViT backbone.
12. Train both models for 5 epochs.
13. Evaluate both models on the test dataset.
14. Calculate accuracy, precision, recall, and F1-score.
15. Compare training time and inference time.
16. Display sample image predictions.

## Model Architecture

### CNN
- Convolutional Layer (32 filters)
- ReLU Activation
- Max Pooling
- Convolutional Layer (64 filters)
- ReLU Activation
- Max Pooling
- Convolutional Layer (128 filters)
- ReLU Activation
- Adaptive Average Pooling
- Fully Connected Layer (10 classes)

### Vision Transformer (ViT)
- Pre-trained model: `google/vit-base-patch16-224`
- Image size: 224 × 224
- Pre-trained backbone: Frozen
- Classification head: Modified for 10 classes
- Optimizer: AdamW

## Experimental Results

| Metric | CNN | Pre-trained ViT |
|---|---:|---:|
| Accuracy | 43.2% | 97.1% |
| Precision | 45.79% | 97.00% |
| Recall | 42.11% | 97.02% |
| F1-Score | 39.22% | 97.00% |
| Training Time | 9.48 sec | 596.22 sec |
| Inference Time | 0.14 sec | 12.91 sec |

## Output
The practical generates:
- Dataset loading and preprocessing results.
- CNN model architecture.
- Pre-trained ViT model loading and initialization.
- Training and validation results.
- CNN vs. ViT performance comparison graph.
- Sample CIFAR-10 image predictions.

## Conclusion
The CNN and pre-trained Vision Transformer models were successfully implemented for CIFAR-10 image classification. The ViT model achieved better classification performance than the CNN model in this experiment. However, it required more training and inference time. This demonstrates the effectiveness of pre-trained Vision Transformer models for image classification.

