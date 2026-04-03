# 🧠 LLM Labs - Large Language Models Laboratory

A comprehensive collection of Jupyter notebooks covering fundamental to advanced concepts in Natural Language Processing (NLP) and Large Language Models (LLMs). This repository is designed to provide hands-on experience through practical implementations, clear explanations, and guided exercises.

---

## 📌 Overview

This repository contains structured laboratory exercises that progressively build your understanding of NLP and LLMs — starting from traditional techniques (like N-grams) to modern architectures such as Transformers and fine-tuning large models.

Each notebook is self-contained and includes:
- Conceptual explanations
- Step-by-step implementations
- Practice exercises (TODOs)
- Evaluation and results

---

## 📚 Notebooks

### 1. Introduction to Sentiment Analysis
- **Topics**: Zero-shot sentiment analysis, DistilBERT fine-tuning, Hugging Face pipelines  
- **Dataset**: IMDb movie reviews  

---

### 2. N-gram Models
- **Topics**: Language modeling, perplexity, next-word prediction  
- **Implementation**: Built from scratch  

---

### 3. Word2Vec
- **Topics**: Word embeddings, Skip-gram vs CBOW  
- **Applications**: Recommendation systems  
- **Datasets**: MovieLens, Online Retail  

---

### 4. LSTM & Sequence Modeling (From Scratch)
- **Topics**: Vanilla RNNs, LSTM architecture, sequence generation  
- **Dataset**: TinyShakespeare  
- **Comparison**: RNN vs LSTM performance  

---

### 5. Attention Mechanism (Without Transformers)
- **Topics**: Seq2Seq models, Bahdanau attention  
- **Task**: English-to-French translation  
- **Extra**: IoT command translation  

---

### 6. Transformer from Scratch
- **Topics**: Multi-head attention, positional encoding, transformer blocks  
- **Dataset**: AG_NEWS  
- **Implementation**: Transformer classifier built from ground up  

---

### 7. BERT
- **Topics**: Fine-tuning BERT for sentiment analysis  
- **Model**: DistilBERT  
- **Dataset**: IMDb  

---

### 8. LLM Fine-Tuning & Inference
- **Topics**:
  - Full fine-tuning vs PEFT  
  - LoRA (Low-Rank Adaptation)  
  - QLoRA (Quantized LoRA)  
  - KV caching for efficient inference  
- **Models**: T5-small, Gemma-2B  

---

### 9. Prompt Engineering
- **Topics**:
  - Zero-shot prompting  
  - Few-shot prompting  
  - Chain-of-Thought (CoT)  
  - System instructions  
  - Prompt optimization strategies  

---

## ⚙️ Requirements

- Python 3.8+
- PyTorch
- Hugging Face Transformers
- Gensim
- NumPy
- Pandas
- Matplotlib
- scikit-learn

---

## 🚀 Installation

```bash
pip install torch transformers datasets evaluate scikit-learn gensim pandas numpy matplotlib