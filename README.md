# 🖼️ Convolutional Neural Network (CNN) — Fashion-MNIST Classification

Image classification using a **Convolutional Neural Network (CNN)** trained on the **Fashion-MNIST** dataset using TensorFlow and Python.

---

## 📋 Project Info

| Field | Details |
|---|---|
| Course | Deep Learning |
| Assignment | CNN Image Classification |
| Dataset | Fashion-MNIST |
| Tools | TensorFlow, Python |

---

## 🎯 Problem Statement

Build a CNN model that can:
- Learn patterns from Fashion-MNIST training images
- Identify clothing categories (shirts, shoes, trousers, etc.)
- Predict classes accurately on unseen/test images

---

## 📂 Dataset Description

| Property | Details |
|---|---|
| Total Images | 70,000 |
| Number of Classes | 10 |
| Image Size | 28 × 28 pixels |
| Image Type | Grayscale |

### Class Labels

| Label | Class |
|---|---|
| 0 | T-shirt/Top |
| 1 | Trouser |
| 2 | Pullover |
| 3 | Dress |
| 4 | Coat |
| 5 | Sandal |
| 6 | Shirt |
| 7 | Sneaker |
| 8 | Bag |
| 9 | Ankle Boot |

---

## 🔧 Data Preprocessing

1. Images reshaped from flat 784-value arrays back into `28 × 28` format
2. Pixel values normalized: `x = x / 255` → range [0, 1]
3. Dataset split into **Training**, **Validation**, and **Test** sets

---

## 🧠 CNN Architecture

```
Input Image (28×28×1)
    ↓
Conv1  →  Pool1 (2×2 MaxPool)
    ↓
Conv2  →  Pool2
    ↓
Conv3 & Conv4  →  Pool3
    ↓
Fully Connected Layer
    ↓
Output Layer (Softmax, 10 classes)
```

### Layer Types

**Convolutional Layer**
- Applies filters/kernels to detect features like edges, textures, and shapes
- Preserves spatial relationships between pixels

**Pooling Layer (MaxPooling)**
- Downsamples feature maps, reducing spatial dimensions
- Lowers computational cost and number of parameters
- Max Pooling selects the maximum value from each neighborhood

**Activation Function (ReLU)**
- Introduces non-linearity
- Allows the model to learn complex patterns in data

**Fully Connected Layer**
- Connects every neuron from the previous layer to the next
- Makes final predictions based on high-level learned features

**Output Layer (Softmax)**
- Outputs probability distribution across 10 classes

---

## ⚙️ Weight Initialization

Proper weight initialization prevents vanishing/exploding gradients.

### Xavier Initialization *(for Sigmoid / Tanh)*
```
W ~ U( -√(6 / n_in + n_out),  √(6 / n_in + n_out) )
```
- Balances variance of inputs and outputs
- Keeps gradients stable across layers
- **Example**: n_in=100, n_out=50 → weight range: (-0.2, 0.2)

### He Initialization *(for ReLU)*
```
W ~ N( 0, √(2 / n_in) )
```
- Weights drawn from normal distribution
- Optimized for deep networks with ReLU
- **Example**: n_in=100 → std deviation = 0.141

---

## 📏 Batch Normalization

Normalizes inputs to each layer so they have:
```
Mean = 0    |    Variance = 1
```

**Benefits:**
- Stabilizes training by reducing internal covariate shift
- Speeds up convergence
- Allows use of higher learning rates

---

## 🛑 Early Stopping

Prevents overfitting by halting training when validation loss stops improving.

- **`patience`** parameter: number of epochs to wait before stopping
- Training stops at the point of best validation performance
- Avoids memorizing training data instead of learning general patterns

---

## 🏋️ Training Pipeline

| Step | Description |
|---|---|
| 1. Data Preparation | Preprocess and reshape images |
| 2. Loss Function | Measures gap between predicted and actual labels |
| 3. Optimizer | Updates weights to minimize loss |
| 4. Backpropagation | Computes gradients w.r.t. weights |
| 5. Evaluation | Accuracy, Precision, Recall, F1-Score |

---

## 📊 Evaluation Metrics

- **Accuracy** — Overall correct predictions
- **Precision** — Correct positive predictions out of all predicted positives
- **Recall** — Correct positive predictions out of all actual positives
- **F1-Score** — Harmonic mean of Precision and Recall

---

## ✅ Key Findings & Conclusion

1. CNN effectively extracts image features using convolutional filters.
2. Deeper architectures improve classification performance.
3. Batch Normalization stabilizes and speeds up training.
4. Early Stopping prevents overfitting on training data.
5. He Initialization works best with ReLU in deeper layers.
6. Xavier Initialization is ideal for Sigmoid/Tanh activations.

> By combining proper architecture design, weight initialization, batch normalization, and early stopping — high accuracy on Fashion-MNIST can be achieved.

---

## 🛠️ Tech Stack

- **Language**: Python 3
- **Framework**: TensorFlow / Keras
- **Libraries**: NumPy, Matplotlib
- **Dataset**: Fashion-MNIST

---

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/your-username/cnn-fashion-mnist.git
cd cnn-fashion-mnist

# Install dependencies
pip install -r requirements.txt

# Run training
python train.py
```

---

## 📁 Project Structure

```
cnn-fashion-mnist/
│
├── data/                  # Dataset files
├── models/                # Saved model weights
├── notebooks/             # Jupyter notebooks (experiments)
└── README.md              # Project documentation
```

---

## 🙏 Acknowledgements

- Dataset: [Fashion-MNIST by Zalando Research](https://github.com/zalandoresearch/fashion-mnist)
- Assignment submitted as part of deep learning coursework at **IIT**

---

> *"CNN automatically detects patterns like edges, shapes, and textures in images, making it ideal for image classification tasks."*
