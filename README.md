# Stellar Abundance Prediction with Machine Learning

This repository contains Jupyter notebooks and trained models for predicting stellar elemental abundances with machine learning.  
The models are trained on stellar data from the **Hypatia Catalog** (Hinkel et al. 2014).  

## Contents
- `O_ML_hypatia.ipynb`: ML pipeline for predicting stellar oxygen abundances.  
- `C_ML_hypatia.ipynb`: ML pipeline for predicting stellar carbon abundances.  
- `best_xgb_O_model.pkl`: trained XGBoost model for oxygen abundances.  
- `best_xgb_C_model.pkl`: trained XGBoost model for carbon abundances.  

## Features
- Uses stellar abundances of **Fe, Si, Mg, Si/Fe, and Mg/Fe** as input features.  
- Trains and evaluates machine learning models on Hypatia data.  
- Provides final saved models ready for direct prediction of **C** and **O** abundances.  

## Requirements
Python 3.x with standard ML and data science libraries (`scikit-learn`, `xgboost`, `pandas`, `matplotlib`, etc.).

## Citation
If you use this code or models in your research, please cite the corresponding publication(s) or acknowledge the repository.
