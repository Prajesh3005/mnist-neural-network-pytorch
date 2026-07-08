# 🧠 MNIST Digit Classification using Neural Network (PyTorch)

<div align="center">

![Python](https://img.shields.io/badge/Python-3.x-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-orange)
![Neural Network](https://img.shields.io/badge/Neural%20Network-ANN-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

</div>


## 📌 Project Overview

This project implements a **Deep Neural Network using PyTorch** to classify handwritten digits from the MNIST dataset.

The model learns directly from pixel values and predicts digits from 0 to 9.

This project demonstrates the fundamentals of Deep Learning including:

- Tensors
- Neural Networks
- Forward Propagation
- Loss Calculation
- Backpropagation
- Optimizer Updates
- Model Evaluation


---

# 🎯 Problem Statement

Given an image of a handwritten digit:

```
28 x 28 pixels
```

The model predicts:

```
0
1
2
3
4
5
6
7
8
9
```

The goal is to teach a neural network to recognize handwritten numbers.


---

# 📂 Dataset

Dataset:

MNIST Handwritten Digits Dataset


Dataset size:

```
Training Images : 60,000

Testing Images  : 10,000
```


Image format:

```
28 × 28 grayscale image

784 pixel values
```


---

# 🧠 Neural Network Architecture


```
Input Image

28 x 28 pixels

        ↓

Flatten Layer

784 features

        ↓

Linear Layer

784 → 128 neurons

        ↓

ReLU Activation

        ↓

Linear Layer

128 → 64 neurons

        ↓

ReLU Activation

        ↓

Output Layer

64 → 10 classes
```


---

# ⚙️ Model Training


Loss Function:


```
CrossEntropyLoss
```


Optimizer:


```
Adam Optimizer
```


Learning Rate:


```
0.001
```


Epochs:


```
5
```


---

# 📉 Training Loss


Training Progress:


```
Epoch 1 Loss: 331.9498

Epoch 2 Loss: 140.7095

Epoch 3 Loss: 94.1619

Epoch 4 Loss: 70.5518

Epoch 5 Loss: 54.3655
```


Loss decreased successfully, showing the neural network learned patterns from images.


---

# 📊 Model Performance


Test Accuracy:


```
97.35%
```


---

# 🔮 Prediction Example


Example:


```
Actual Digit:

7


Model Prediction:

7
```


![Prediction](images/prediction.png)


---

# 🔄 Deep Learning Pipeline


```
MNIST Images

      ↓

Convert to Tensor

      ↓

DataLoader Batches

      ↓

Forward Pass

      ↓

Calculate Loss

      ↓

Backpropagation

      ↓

Update Weights

      ↓

Prediction
```


---

# 🛠 Tech Stack


| Technology | Purpose |
|-|-|
| Python | Programming |
| PyTorch | Deep Learning |
| Torchvision | Dataset Handling |
| Matplotlib | Visualization |
| Jupyter Notebook | Development |


---

# 📁 Project Structure


```
MNIST-Neural-Network-PyTorch/

│
├── data/

├── images/
│     └── prediction.png

├── models/
│     └── mnist_neural_network.pth

├── MNIST_Neural_Network_PyTorch.ipynb

├── README.md

├── requirements.txt

└── .gitignore
```


---

# 📚 Key Learnings


✔ PyTorch Tensors  
✔ Neural Network Layers  
✔ Activation Functions  
✔ Forward Propagation  
✔ Backpropagation  
✔ Gradient Descent  
✔ Adam Optimizer  
✔ Model Saving  


---

# 👨‍💻 Author

Prajesh Patel

Deep Learning & AI Portfolio Project

⭐ Building neural networks from fundamentals.
