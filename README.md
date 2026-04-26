A machine learning project focused on detecting cyberattacks in digital 
banking systems using network traffic and user behavior features.

Overview
This model was built as part of a research paper on Zero Trust security 
and ML-based intrusion detection. Two classification models were trained, 
optimized, and evaluated on a real cybersecurity dataset.

Model Results

| Model               | Accuracy | Precision | Recall | F1-Score |
|---------------------|----------|-----------|--------|----------|
| Logistic Regression | 0.73     | 0.73      | 0.72   | 0.72     |
| Random Forest       | **0.88** | **0.90**  | **0.88** | **0.88** |

Tech Stack
- Python
- Scikit-learn
- Pandas & NumPy
- Matplotlib & Seaborn
- Jupyter Notebook

Pipeline
1. Data Preprocessing (encoding, normalization, missing values)
2. Exploratory Data Analysis (correlation heatmap)
3. Model Training (Logistic Regression & Random Forest)
4. Hyperparameter Optimization
5. Evaluation (Accuracy, Precision, Recall, F1-Score)

Dataset
Cybersecurity Intrusion Detection Dataset — sourced from Kaggle.
