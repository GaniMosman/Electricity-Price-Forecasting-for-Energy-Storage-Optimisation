# Deep Time-Series Models Meet Volatility: Multi-Horizon Electricity Price Forecasting in the Australian National Electricity Market

This repository contains the code, data, and supplementary materials for the research article:

"Deep Time-Series Models Meet Volatility: Multi-Horizon Electricity Price Forecasting in the Australian National Electricity Market"
https://doi.org/10.48550/arXiv.2602.01157

### 🔹 `Models.py`
Contains implementations of standard deep learning models evaluated in the study: 
- LSTM
- CNN-LSTM
- Transformer

### 🔹 `TSLib/`

Includes implementations of **state-of-the-art deep time series models** used in the study: 
- TimesNet
- DLinear
- TimeMixer
- Mamba
- TimeXer
- iTransformer

This module is adapted from the original repository:

- Time-Series-Library: https://github.com/thuml/Time-Series-Library

We acknowledge and thank the authors for making their code publicly available.

### 🔹 `Data/`

Contains all five datasets used in the experiments, corresponding to the regions of the Australian National Electricity Market (NEM):

- New South Wales (NSW)  
- Queensland (QLD)  
- South Australia (SA)  
- Victoria (VIC)  
- Tasmania (TAS)  

### 🔹 `Supplementary-Material/`
Contains additional materials supporting the results presented in the paper: 
- Hyperparameter search results 
- Intraday performance plots

### 🔹 `Other Supporting Python Files`

The remaining Python scripts provide supporting functionality: 
- Training pipelines - Pipeline.py and Trainer.py
- Hyperparameter optimisation - HPO_Pipeline.py
- Evaluation and metrics - Evaluation.py
- Data preprocessing and feature engineering- DataPreparation.py
- Utility - Utils.py

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/GaniMosman/Multi-Horizon-EPF-NEM.git
cd Multi-Horizon-EPF-NEM
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## 📖 Citation

If you use this repository, please cite the paper:

```bibtex
@article{gani2026deep,
  title={Deep Time-Series Models Meet Volatility: Multi-Horizon Electricity Price Forecasting in the Australian National Electricity Market},
  author={Gani, Mohammed Osman and He, Zhipeng and Ouyang, Chun and Khalifa, Sara},
  journal={arXiv preprint arXiv:2602.01157},
  year={2026},
  doi={10.48550/arXiv.2602.01157}
}
```
