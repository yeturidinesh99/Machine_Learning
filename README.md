# Recurrent Neural Networks for Sentiment Analysis: RNN vs LSTM vs GRU

##  Overview
This project investigates how different recurrent neural network architectures perform on sentiment analysis tasks.

The focus is on comparing:
- Simple RNN
- Long Short-Term Memory (LSTM)
- Gated Recurrent Unit (GRU)

The goal is to evaluate how effectively each model captures sequential dependencies in text data.

---

##  Objectives

- Model sequential text data using RNN-based architectures  
- Compare performance across different recurrent models  
- Analyse training behaviour using loss and accuracy curves  
- Evaluate classification performance using confusion matrices  
- Interpret model predictions on real text samples  

---

##  Dataset

The project uses the IMDB Movie Reviews dataset, containing 50,000 reviews labelled as positive or negative.

Text data is preprocessed through:
- Tokenization  
- Vocabulary limiting (top 10,000 words)  
- Sequence padding (fixed length)  

---

##  Methodology

### 1. Data Processing
- Integer encoding of words  
- Sequence padding for uniform input  

### 2. Model Architectures
- Simple RNN (baseline)
- LSTM (long-term memory modelling)
- GRU (efficient gated architecture)

### 3. Training Strategy
- Binary classification using sigmoid output  
- Adam optimizer  
- Reduced epochs for computational efficiency  

---

##  Results

Key observations:

- LSTM achieved the highest validation accuracy  
- GRU performed competitively with faster convergence  
- Simple RNN showed limitations in capturing long-term dependencies  

---

##  Visual Outputs

- Validation loss comparison  
- Validation accuracy comparison  
- Final accuracy bar chart  
- Confusion matrix  
- Sample predictions  
