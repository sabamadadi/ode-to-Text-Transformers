# Code Summarization with Transformer Sequence-to-Sequence Models

## Abstract
Automatic code summarization aims to generate concise docstrings for functions and methods, improving software documentation, maintenance, and searchability. In this project, we fine-tune pre-trained sequence-to-sequence Transformer models (CodeT5 and PLBART) on the CodeXGLUE CT Code-to-Text dataset for Python. We describe preprocessing steps to avoid data leakage, tokenizer and length choices, training setups, evaluation protocols, and error analysis. Experiments on a small subset (1%) demonstrate realistic BLEU and ROUGE scores when leakage is prevented, while highlighting the sensitivity of models to hyperparameters. This work provides a reproducible pipeline and critical observations for future large-scale experiments.

---

## 1. Introduction
Modern software development generates vast amounts of code requiring documentation. Writing docstrings manually is time-consuming and often neglected. Automatic code summarization — mapping code to natural language — provides a potential solution. Pre-trained Transformer encoder-decoder models such as CodeT5 and PLBART, trained on natural and programming languages, have demonstrated promising results.  

This work investigates fine-tuning small versions of these models on the CodeXGLUE Code-to-Text dataset (Python subset). We focus on (i) careful preprocessing to prevent target leakage, (ii) training on a restricted subset for rapid iteration, and (iii) evaluation via BLEU and ROUGE.  

**Contributions:**
- End-to-end pipeline for fine-tuning code-to-text models.
- Analysis of preprocessing strategies and their impact.
- Empirical results on CodeT5 and PLBART with small-scale experiments.
- Error analysis and discussion of limitations.

---

## 2. Dataset
We use the **CodeXGLUE CT Code-to-Text (Python)** dataset, which pairs Python functions with human-written docstrings.  

### 2.1 Data Leakage Problem
The dataset includes docstrings in the function body. Without cleaning, the model can trivially copy the target. To avoid this, we remove triple-quoted strings immediately following function headers.  

### 2.2 Subset for Experiments
To accelerate training, we use only 1% of the dataset. This allows quick exploration but results should not be interpreted as state-of-the-art.

---

## 3. Preprocessing

### 3.1 Docstring Removal
Docstrings are stripped from the code using regex substitution. This ensures that the target sequence is not present verbatim in the input.

### 3.2 Token Length Analysis
We plot histograms of input (code) and output (docstring) token lengths to choose maximum sequence lengths.


<div align="center">

#### 🔹 *Histogram of input (code) token lengths.*
<img src="Images/1.png" alt="" width="65%"/>

</div>


<div align="center">

#### 🔹 *Histogram of output (docstring) token lengths.*
<img src="Images/2.png" alt="" width="65%"/>

</div>


### 3.3 Tokenization
- Input prefix: `"Summarize Python: "`.  
- Maximum lengths: `512` for inputs, `128` for outputs.  
- Padding and truncation applied.

---

## 4. Models

### 4.1 CodeT5
We fine-tune the small checkpoint `Salesforce/codet5-small`, a Transformer encoder-decoder pre-trained on code and natural language.

### 4.2 PLBART
We also evaluate PLBART (small variant), a BART model adapted for programming languages.

---

## 5. Training

### 5.1 Hyperparameters
- Optimizer: AdamW  
- Learning rates: `2e-5` and `5e-5` tested  
- Batch size: 8  
- Epochs: 10  
- Weight decay: 0.01  

### 5.2 Training Curves
We monitor training and validation loss.  

<div align="center">

#### 🔹 *Training and validation loss curves for CodeT5 (lr=2e-5).*
<img src="Images/3.png" alt="" width="65%"/>

</div>

<div align="center">

#### 🔹 *Training and validation loss curves for CodeT5 (lr=5e-5).*
<img src="Images/4.png" alt="" width="65%"/>

</div>


<div align="center">

#### 🔹 *Training and validation loss curves for PLBART.*
<img src="Images/5.png" alt="" width="65%"/>

</div>

---

## 6. Evaluation

### 6.1 Metrics
- **BLEU** (Papineni et al., 2002)  
- **ROUGE** (Lin, 2004)  
- **CodeBLEU** (recommended for future work)

### 6.2 Quantitative Results
When docstrings are **not removed**, BLEU ≈ 0.98 after a few epochs (leakage).  
When docstrings are properly removed, BLEU ≈ 0.27 on the 1% subset — a realistic baseline.   

---

## 7. Discussion
- **Data leakage** is the single most critical issue; ignoring it leads to meaningless results.  
- **Hyperparameter sensitivity:** Small changes in learning rate strongly affect generalization.  
- **Docstring length:** Short, formulaic docstrings are learned more easily than long descriptive ones.  
- **Model capacity vs. dataset size:** Scaling data and model size should yield substantial improvements.

---

## 8. Conclusion
We presented a reproducible pipeline for fine-tuning Transformer models (CodeT5 and PLBART) for Python code summarization. Careful preprocessing is essential to obtain meaningful results. Experiments on a small subset demonstrate the challenges and potential of this task. Future work will explore larger datasets, CodeBLEU evaluation, and scaling to larger checkpoints.

---

## 9. References
- [1] Wang, Z., et al. (2020). *CodeXGLUE: A Machine Learning Benchmark Dataset for Code Understanding and Generation.*  
- [2] Wang, S., et al. (2021). *CodeT5: Identifier-aware Unified Pre-trained Encoder-Decoder Models for Code Understanding and Generation.*  
- [3] Ahmad, W. U., et al. (2021). *PLBART: Programming Language BART.*  
- [4] Wolf, T., et al. (2020). *Transformers: State-of-the-Art Natural Language Processing.*  
- [5] Papineni, K., et al. (2002). *BLEU: a Method for Automatic Evaluation of Machine Translation.*  
- [6] Lin, C.-Y. (2004). *ROUGE: A Package for Automatic Evaluation of Summaries.*  

---
