# Code-Mix Sentiment Analysis on Hinglish Tweets using Multilingual Transformer Ensembles

## Overview

This project presents a multilingual Transformer-based approach for sentiment analysis of Hinglish (Hindi-English code-mixed) tweets. The primary objective is to improve sentiment classification performance by combining multiple fine-tuned Transformer models through an optimized weighted ensemble.

The project evaluates five multilingual language models and demonstrates that a constrained weighted ensemble outperforms the best individual model in terms of weighted F1-score.

This work was completed as a group project as part of the Introduction to Artificial Intelligence course at Manipal Institute of Technology.

---

## Problem Statement

Sentiment analysis on code-mixed languages such as Hinglish is significantly more challenging than monolingual NLP due to:

- Code-mixing between Hindi and English
- Romanized Hindi spellings
- Transliteration inconsistencies
- Informal grammar and social media slang
- High Out-of-Vocabulary (OOV) rates

Traditional machine learning models struggle with these challenges, motivating the use of multilingual Transformer architectures.

---

## Objectives

- Fine-tune multiple multilingual Transformer models for Hinglish sentiment classification.
- Compare the performance of individual Transformer models.
- Develop an optimized weighted ensemble using constrained optimization.
- Improve classification performance over individual models and equal-weight ensemble methods.

---

## Models Evaluated

The following Transformer models were fine-tuned and evaluated:

- mBERT (Multilingual BERT)
- XLM-RoBERTa
- MuRIL
- Hindi-BERT
- IndicBERT

The top three performing models were selected for ensemble learning.

---

## Ensemble Method

Instead of assigning equal weights to each model, this project performs constrained optimization using the Sequential Least Squares Programming (SLSQP) algorithm to determine the optimal ensemble weights.

Final optimized weights:

| Model | Weight |
|--------|--------|
| mBERT | 0.50 |
| XLM-RoBERTa | 0.30 |
| MuRIL | 0.20 |

---

## Dataset

A custom Hinglish Sentiment Dataset consisting of code-mixed Hindi-English tweets was used.

Dataset Statistics:

- Training Samples: **14,569**
- Test Samples: **2,999**

Each tweet belongs to one of three sentiment classes:

- Positive
- Neutral
- Negative

---

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Scikit-learn
- SciPy
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook

---

## Results

### Individual Model Performance

| Model | Weighted F1 |
|--------|------------:|
| mBERT | 0.9018 |
| MuRIL | 0.8707 |
| XLM-RoBERTa | 0.8451 |
| Hindi-BERT | 0.8200 |
| IndicBERT | 0.7900 |

### Ensemble Performance

| Method | Weighted F1 |
|---------|------------:|
| Best Individual Model (mBERT) | 0.9018 |
| Equal Weight Ensemble | 0.8997 |
| **Optimized Weighted Ensemble** | **0.9088** |

The optimized ensemble achieved the highest overall performance by effectively combining the strengths of the top-performing Transformer models.

---

## Repository Contents

```
.
├── notebook/
│   └── Hinglish_Sentiment_Analysis.ipynb
│
├── paper/
│   └── IEEE_Paper.pdf
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Research Paper

An IEEE-format research paper describing the methodology, experiments, evaluation metrics, and results is included in this repository.

---

## Team Members

This project was developed by:

- Vijay Eswaran
- Ishan Chowdhury
- Soham Gupta
- L. Srivatsan
- Mitul Agrawal
- Kshitij Verma

Department of Computer Science & Engineering  
Manipal Institute of Technology, Manipal

---

## Acknowledgements

We would like to thank the Department of Computer Science & Engineering, Manipal Institute of Technology, for providing the opportunity and resources to carry out this project.

---

## License

This repository is intended for educational and research purposes.

## Future Work

- Evaluate additional multilingual Transformer architectures.
- Explore larger code-mixed datasets.
- Deploy the ensemble as a real-time sentiment analysis API.
- Investigate parameter-efficient fine-tuning techniques such as LoRA.