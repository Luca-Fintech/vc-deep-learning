# Deep Learning for Fine-Grained Animal Breed Classification

Comparative study of CNN and Vision Transformer architectures for classifying 37 breeds of cats and dogs.

## 📊 Project Overview

This project compares three state-of-the-art deep learning architectures on the Oxford-IIIT Pets dataset:
- **ResNet-50**: 91.01% accuracy (best overall)
- **EfficientNet-B0**: 88.14% accuracy (most efficient)
- **ViT-Base**: 90.38% accuracy (transformer-based)

## 🗂️ Repository Structure

```
.
├── notebooks/
│   └── main.ipynb          # Complete experimental notebook
├── outputs/
│   ├── *.png               # Generated visualizations
│   └── *.pth               # Trained model checkpoints (not in repo)
├── report.tex              # LaTeX source for academic paper
├── report.pdf              # Final report (IEEE format)
└── references.bib          # Bibliography
```

## 🚀 Key Results

| Model | Accuracy | F1-Score | Parameters |
|-------|----------|----------|------------|
| ResNet-50 | **91.01%** | 90.86% | 23.6M |
| EfficientNet-B0 | 88.14% | 87.28% | **4.1M** |
| ViT-Base | 90.38% | 90.19% | 85.8M |

## 📈 Highlights

- **Best Performance**: ResNet-50 achieves 91% accuracy with healthy generalization
- **Most Efficient**: EfficientNet-B0 with only 4.1M parameters
- **Interpretability**: Grad-CAM and attention visualization showing CNN vs Transformer behavior

## 🛠️ Technologies

- PyTorch 2.9.1
- timm (PyTorch Image Models)
- Grad-CAM for CNN interpretability
- Oxford-IIIT Pets dataset (7,349 images, 37 classes)

## 👥 Authors

Luca Rougemont, Shamieh George, Ait Said Myriam, Sfouli Mohamed Aymane

**ESILV - Machine Vision Course**

## 📄 License

This project is part of academic coursework at ESILV.
