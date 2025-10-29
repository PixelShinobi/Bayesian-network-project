# Bayesian Network Implementation for Heart Disease Prediction

A professional implementation of Bayesian Networks for medical diagnosis using real-world clinical data.

## Project Overview

This project demonstrates a complete Bayesian Network implementation for predicting heart disease from patient clinical features. The model uses **automatic structure learning** to discover causal relationships directly from data, then learns parameters from a real-world heart disease dataset from Kaggle.

**Key Highlights:**
- **Automatic structure learning** using Hill Climbing Search algorithm
- K2 Score (Bayesian scoring) for optimal structure selection
- Maximum Likelihood Estimation for parameter learning
- Variable Elimination algorithm for probabilistic inference
- Comprehensive model evaluation with ROC AUC analysis
- Multiple patient risk profile demonstrations

## Dataset

**Source:** Kaggle - Heart Disease Dataset (Cleveland, Hungary, Switzerland, VA Long Beach)
**Size:** 1,190 patient records
**Features:** Age, sex, chest pain type, blood pressure, cholesterol, fasting blood sugar, heart rate, exercise angina, and more
**Target:** Binary classification (disease / no disease)

## Technical Implementation

### Model Architecture
- **Network Type:** Bayesian Network (Probabilistic Graphical Model)
- **Structure Learning:** Hill Climbing Search with K2 scoring
- **Parameter Estimation:** Maximum Likelihood Estimation (MLE)
- **Inference Method:** Variable Elimination (exact inference)
- **Evaluation Metrics:** Accuracy, ROC AUC, Precision, Recall, F1-Score

### Structure Learning Algorithm
The Bayesian Network structure is automatically discovered from data using:
- **Hill Climbing Search:** Iteratively optimizes network structure by adding/removing/reversing edges
- **K2 Score:** Bayesian scoring function that balances model fit against complexity to prevent overfitting
- **Data-Driven:** Discovers causal relationships directly from patient data (no manual domain expertise required)

## Installation

### Prerequisites
- Python 3.8+
- Jupyter Notebook

### Setup

1. **Navigate to project directory:**
```bash
cd bayesian-networks-tutorial
```

2. **Create virtual environment:**
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python -m venv venv
source venv/bin/activate
```

3. **Install dependencies:**
```bash
pip install -r requirements.txt
```

4. **Launch Jupyter Notebook:**
```bash
jupyter notebook bayesian_networks_tutorial.ipynb
```

## Project Structure

```
bayesian-networks-tutorial/
├── bayesian_networks_tutorial.ipynb  # Main implementation notebook
├── requirements.txt                   # Python dependencies
├── README.md                          # Project documentation
└── data/
    └── heart_statlog_cleveland_hungary_final.csv  # Heart disease dataset
```

## Usage

Execute the notebook cells sequentially to:
1. Load and preprocess the heart disease dataset
2. **Automatically learn** the Bayesian Network structure from data
3. Learn parameters using Maximum Likelihood Estimation
4. Perform probabilistic inference
5. Evaluate model performance
6. Demonstrate risk assessment for different patient profiles

## Results

The model achieves:
- Competitive accuracy on heart disease prediction
- Interpretable probabilistic reasoning
- Patient-specific risk assessment
- Clear visualization of learned relationships

## Technologies Used

- **pgmpy** - Probabilistic Graphical Models framework
- **pandas** - Data manipulation
- **numpy** - Numerical computing
- **scikit-learn** - ML metrics and preprocessing
- **matplotlib/seaborn** - Visualization
- **networkx** - Network graph visualization

## Features Demonstrated

1. **Data Preprocessing**
   - Discretization of continuous variables
   - Feature engineering for BN compatibility
   - Train/test stratified splitting

2. **Bayesian Network Structure Learning**
   - Automatic structure discovery using Hill Climbing
   - K2 Score for model selection
   - DAG validation
   - Network visualization

3. **Parameter Learning**
   - Maximum Likelihood Estimation
   - CPD learning from training data
   - Model validation

4. **Probabilistic Inference**
   - Variable Elimination algorithm
   - Evidence-based reasoning
   - Probability queries

5. **Model Evaluation**
   - Confusion matrix
   - ROC curve and AUC score
   - Classification metrics
   - Patient profile demonstrations

## Skills Demonstrated

- Probabilistic Graphical Models (Bayesian Networks)
- **Structure learning algorithms** (Hill Climbing Search)
- **Model selection** (K2 Score / Bayesian scoring)
- Maximum Likelihood parameter estimation
- Exact inference algorithms (Variable Elimination)
- Data preprocessing for categorical models
- Model evaluation and visualization
- Python scientific computing stack

## References

- pgmpy Documentation: https://pgmpy.org/
- Dataset: Kaggle Heart Disease Dataset
- Theory: "Probabilistic Graphical Models" by Daphne Koller

## License

This project is for demonstration and educational purposes.

## Author

Professional implementation demonstrating Bayesian Network ML capabilities.
