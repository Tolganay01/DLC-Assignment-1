\# Deep Learning in Cybersecurity — Assignment 1



\## Project Overview



This project investigates the application of machine learning and deep learning techniques for binary network intrusion detection using the CICIDS2017 dataset.



\## Completed Tasks



\- Task 1: Dataset Quality Audit

\- Task 2: Cleaning and Leakage-Free Splits

\- Task 3: Classical Baselines

\- Task 4: MLP in PyTorch

\- Task 5: Evaluation, Comparison and Error Analysis

\- Task 6: Leakage Experiment



\## Dataset



CICIDS2017:



https://www.unb.ca/cic/datasets/ids-2017.html



Original dataset: 2,830,743 records.



Cleaned dataset: 2,199,160 records.



Processed features: 62.



\## Models



\- Logistic Regression

\- Histogram Gradient Boosting

\- Multilayer Perceptron (MLP)



\## Results



| Model | PR-AUC | F1-score |

|---|---:|---:|

| Logistic Regression | 0.967168 | 0.901557 |

| Histogram Gradient Boosting | 0.999233 | 0.996756 |

| MLP | 0.997816 | 0.980442 |



Histogram Gradient Boosting achieved the best overall test performance.



\## Environment



\- Python 3.12.10

\- Visual Studio Code

\- Jupyter Notebook

\- Pandas

\- NumPy

\- Scikit-learn

\- Matplotlib

\- Seaborn

\- PyTorch (CPU)



\## Reproduction



1\. Download the CICIDS2017 MachineLearningCSV archive and its checksum file.

2\. Place both files in the data directory.

3\. Create a Python virtual environment.

4\. Install the dependencies using `pip install -r requirements.txt`.

5\. Open DLC\_Assignment\_1.ipynb.

6\. Execute the notebook cells sequentially.



The random seed used for dataset splitting is 42.



\## Authors



Names: Orazaliyeva Tolganay, Sigabat Amina, Dorosh Valentina  



Group: CS-2430



Astana IT University

