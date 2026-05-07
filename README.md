# Oxford-IIIT Pet Classification Assignment

This repository contains a comprehensive deep learning project focused on classifying 37 breeds of cats and dogs using the **Oxford-IIIT-Pet dataset**. The project was developed as part of a University of Bologna (UNIBO) Image Processing and Computer Vision assignment.

## 👥 Authors
* **Jeanritah Roenah Birungi**
* **Luwam Major Kefali**
* **Margarita Maria Mejia Jaramillo**

## 🎯 Project Objectives
The main goal of this project is to build and evaluate neural network architectures for multi-class image classification. It is divided into two major phases:
1.  **Custom CNN Design:** Designing and training a Convolutional Neural Network (CNN) from scratch using PyTorch layers.
2.  **Fine-tuning (Transfer Learning):** Fine-tuning a pre-trained state-of-the-art network provided by `torchvision`.

## 📂 Dataset
The project uses the **Oxford-IIIT-Pet dataset**, which includes:
* 37 different breeds (Cats and Dogs).
* Standardized preprocessing: Images resized to 160x160.
* **Data Augmentation:** Random resized cropping, horizontal flipping, and color jitter to improve generalization.
* **Normalization:** Applied using ImageNet statistics for training stability.

## 🔬 Methodology

### 1. Custom CNN & Ablation Study
A custom architecture was built using `torch.nn` modules. An **ablation study** was performed to validate design choices, such as:
* Impact of specific layers (Convolutional, Pooling, Dropout).
* Effectiveness of Batch Normalization.
* Optimizer comparisons (e.g., Adam vs SGD).

The target performance for this scratch-built model was approximately **60% accuracy** on the test set.

### 2. Transfer Learning
We leveraged pre-trained weights to observe the jump in performance compared to the scratch-built model. Various fine-tuning strategies were explored:
* Updating only the classifier head.
* Fine-tuning specific deep layers (e.g., `layer4`).
* Full model fine-tuning.

## 🛠 Tech Stack
* **Language:** Python
* **Framework:** PyTorch
* **Libraries:** `torchvision`, `torchmetrics`, `numpy`, `pandas`, `PIL`, `matplotlib`.
* **Environment:** Google Colab (with Drive integration for checkpointing).

## 📊 Results Summary
The notebook includes detailed metrics, including:
* **Training & Validation Loss/Accuracy** plots.
* **Ablation Study Results:** A comparison table showing how performance drops when key components are removed.
* **Fine-tuned Model Metrics:** Comparative analysis of accuracy and loss across different fine-tuning strategies.

## 🚀 How to Run
1.  Open the `assignment_module_two.ipynb` in Google Colab.
2.  Ensure you have a GPU runtime enabled.
3.  The notebook will automatically clone the required dataset repository and install dependencies like `torchmetrics`.
4.  Run the cells sequentially to reproduce the data loading, training, and evaluation phases.
