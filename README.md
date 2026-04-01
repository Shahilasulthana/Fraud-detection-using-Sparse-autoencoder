# 🛡️ Credit Card Fraud Detection using Sparse Autoencoder

## 🎯 Project Overview

This project implements an **unsupervised fraud detection system** using a **Sparse Autoencoder** neural network to identify fraudulent credit card transactions. Unlike traditional supervised approaches, this method doesn't require labeled fraud data for training - it learns the patterns of legitimate transactions and flags anomalies based on reconstruction error.

### Why This Approach?
- **Handles Imbalanced Data**: Trains only on normal transactions (99.83% of data)
- **Detects Novel Fraud**: Can identify new fraud patterns not seen before
- **Interpretable**: Reconstruction error provides a clear fraud score
- **Scalable**: Efficient enough for real-time transaction processing

## ✨ Key Features

- ✅ **Unsupervised Learning**: No need for labeled fraud data during training
- ✅ **Sparse Representations**: L1 regularization forces learning of important features
- ✅ **Anomaly Scoring**: Reconstruction error as a natural fraud probability score
- ✅ **Robust Preprocessing**: Handles outliers using RobustScaler
- ✅ **Visual Analytics**: Comprehensive plots and metrics for model evaluation
- ✅ **Easy Deployment**: Ready-to-use prediction API structure
- ✅ **Configurable**: Easy hyperparameter tuning for different datasets

## 🔧 How It Works

### Core Concept
The autoencoder learns to compress and reconstruct normal transactions. Since it's never trained on fraudulent transactions, it will fail to reconstruct them properly, resulting in high reconstruction error.

```mermaid
graph LR
    A[Transaction] --> B[Encoder]
    B --> C[Bottleneck<br/>Compressed Representation]
    C --> D[Decoder]
    D --> E[Reconstruction]
    E --> F{Calculate Error}
    F --> G[Error > Threshold?]
    G -->|Yes| H[FRAUD ALERT]
    G -->|No| I[Normal Transaction]
