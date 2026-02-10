# Epileptic Seizure Detection

This project focuses on epileptic seizure detection using a hybrid deep learning model combining:
- Graph Convolutional Networks (GCN)
- Graph Attention Networks (GAT)
- Gated Recurrent Units (GRU)

## Dataset
Physiological signals collected from Empatica E4 devices.

## Model Architecture
GCN + GAT → GRU → Fully Connected Layer

## How to Run
```bash
pip install -r requirements.txt
python train.py
