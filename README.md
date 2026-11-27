
# SecureFedChain

### Blockchain-Integrated Federated Learning for Financial Fraud Detection

## Overview

SecureFedChain is a Python-based research framework that explores the integration of blockchain, federated learning, and machine learning techniques for financial fraud detection.

The framework simulates decentralized model training across multiple clients, compares federated aggregation methods, and explores blockchain-based record keeping, anomaly detection, and privacy-preserving techniques.

### Key Features

- Federated Learning with multiple clients
- FedAvg, FedProx-inspired, and Hybrid Aggregation
- Blockchain-based record keeping using SHA-256
- Practical Byzantine Fault Tolerance (PBFT) simulation
- Isolation Forest-based anomaly detection
- Neural networks using TensorFlow and Keras
- Performance evaluation and visualization
- Automatic dataset downloading from Kaggle

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/shoaib-devpy/SecureFedChain.git
cd SecureFedChain
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate on macOS/Linux:

```bash
source venv/bin/activate
```

Activate on Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Framework

```bash
python main.py
```

The dataset will be downloaded automatically from Kaggle if it is not available locally. Experimental figures and performance visualizations will be saved in the `plots/` directory.

## Dataset

[Credit Card Fraud Detection Dataset 2023](https://www.kaggle.com/datasets/nelgiriyewithana/credit-card-fraud-detection-dataset-2023)

## Technologies

Python | TensorFlow | Keras | NumPy | Pandas | Scikit-learn | Matplotlib | Seaborn | Blockchain

## Author

**Shoaib Hayat**

[GitHub](https://github.com/shoaib-devpy)

---

Developed for academic research and experimental exploration of blockchain-integrated federated learning and trustworthy machine learning.
