# Skin Disease Detection Using ResNet50, CBAM and Metadata Fusion

## Overview
This project presents an advanced deep learning-based medical imaging system for automated skin disease classification using dermoscopic images and patient metadata. The model combines transfer learning, attention mechanisms, and multimodal feature fusion to improve classification performance on imbalanced medical datasets.

The system was trained on the HAM10000 dataset and achieved strong performance across both majority and minority skin disease classes.

---

# Features
- Deep CNN-based skin disease classification
- Transfer Learning using pretrained ResNet50
- CBAM (Convolutional Block Attention Module)
- Metadata Fusion (age, gender, lesion localization)
- WeightedRandomSampler for class imbalance handling
- Fine-tuning of deeper ResNet layers
- Medical image augmentation
- Multimodal deep learning pipeline

---

# Dataset
Dataset Used:
HAM10000 (Human Against Machine with 10000 Training Images)

Dataset contains:
- 10,015 dermoscopic images
- 7 skin disease classes
- Clinical metadata

## Classes
- nv — Melanocytic nevi
- mel — Melanoma
- bkl — Benign keratosis-like lesions
- bcc — Basal cell carcinoma
- akiec — Actinic keratoses
- vasc — Vascular lesions
- df — Dermatofibroma

## Metadata Used
- Age
- Gender
- Lesion Localization

---

# Transfer Learning
This project uses **Transfer Learning** with a pretrained ResNet50 model.

Instead of training a CNN from scratch, pretrained ImageNet weights were used to leverage previously learned visual features such as:
- edges
- textures
- shapes
- patterns

This significantly improved:
- training speed
- feature extraction quality
- model generalization

## Fine-Tuning Strategy
Training was performed in multiple stages:

### Stage 1
- ResNet backbone frozen
- Only CBAM, metadata layers, and classifier trained

### Stage 2
- ResNet `layer4` unfrozen for fine-tuning

### Stage 3
- Additional fine-tuning by unfreezing:
  - `layer3`
  - `layer4`

This allowed deeper medical feature adaptation for skin lesion classification.

---

# Model Architecture

## 1. ResNet50 Backbone
A pretrained ResNet50 CNN was used as the feature extractor.

Why ResNet50?
- Deep residual learning
- Strong transfer learning capability
- Excellent feature extraction performance

---

## 2. CBAM Attention Module
CBAM was added after the CNN backbone to improve feature representation.

CBAM consists of:
- Channel Attention
- Spatial Attention

This helps the model focus on:
- important lesion regions
- disease-specific textures
- relevant spatial information

---

## 3. Metadata Fusion
Clinical metadata features were numerically encoded and processed through an MLP.

Metadata features:
- Age
- Gender
- Body location

The metadata feature vector was fused with image features before final classification.

---

# Handling Class Imbalance
The dataset was highly imbalanced.

To solve this:
- WeightedRandomSampler was used
- Minority classes were sampled more frequently during training

This improved:
- minority class recall
- balanced learning

---

# Data Augmentation
Applied augmentations:
- Horizontal Flip
- Vertical Flip
- Rotation
- Color Jitter
- Image Normalization

These augmentations improved model generalization.

---

# Final Results

## Best Validation Accuracy
82.78%

## Classification Performance

| Metric | Score |
|---|---|
| Accuracy | 82.78% |
| Weighted F1 Score | 0.84 |
| Macro F1 Score | 0.76 |

## Strong Minority Class Recall
- df → 0.96
- vasc → 0.89
- mel → 0.74

---

# Technologies Used
- Python
- PyTorch
- torchvision
- scikit-learn
- PIL
- Google Colab

---

# Key Concepts Demonstrated
- Transfer Learning
- CNN Fine-Tuning
- Attention Mechanisms
- Multimodal Deep Learning
- Medical Image Classification
- Imbalanced Dataset Handling
- Feature Fusion
- Deep Learning Optimization

---

# Future Improvements
Potential future improvements:
- EfficientNet backbone
- Test-Time Augmentation (TTA)
- Focal Loss
- Grad-CAM visualizations
- Ensemble learning

---

# Conclusion
This project demonstrates an advanced multimodal medical imaging pipeline using transfer learning, ResNet50, CBAM attention, and metadata fusion for skin disease classification. The system effectively handled class imbalance and achieved strong performance across both majority and minority disease classes while leveraging deep transfer learning and attention-based feature extraction.
