# Insurance Cost Prediction using PyTorch

## Project Overview

This project implements a Neural Network using PyTorch to predict medical insurance charges based on customer information such as age, BMI, smoking status, region, and number of children.

The model is trained on an insurance dataset and demonstrates the application of deep learning to a regression problem.

## Dataset Features

* age
* sex
* bmi
* children
* smoker
* region

### Target Variable

* charges

## Technologies Used

* Python
* PyTorch
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Jupyter Notebook

## Data Preprocessing

* One-Hot Encoding of categorical features
* Feature Scaling
* Train-Test Split

## Model

The neural network was built using PyTorch and trained to predict insurance charges.

### Components Used

* Linear Layers
* ReLU Activation Function
* MSE Loss Function
* Adam Optimizer

## Files

* `TrainingRegressionModel.ipynb` — Complete notebook containing preprocessing, model training, and evaluation.
* `requirements.txt` — Project dependencies.
* `datasets/` — Dataset used for training and testing.

## Installation

```bash
git clone https://github.com/Jainbhoomika/Neural-Networks.git
cd Neural-Networks
pip install -r requirements.txt
```

## Running the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
TrainingRegressionModel.ipynb
```

and run the notebook cells.

## Learning Outcomes

* Data preprocessing using Scikit-learn
* Building regression models with PyTorch
* Training and evaluating neural networks
* Working with real-world tabular datasets

## Author

Bhoomika Jain
