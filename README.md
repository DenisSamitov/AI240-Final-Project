# Machine Failure Prediction Using Sensor Data
## Comparing Logistic Regression and Decision Tree


**Author:** Denis Samitov  
**Course:** AI240 — Programming Machine Learning, Fall 2026  
**Status:** Final submission.


## Project objective
Compare Logistic Regression and a Decision Tree for classifying machine failure from five numerical measurements and a categorical product type. Evaluate the tradeoff between missed failures and false alarms on one shared holdout set.


## Open the project

- [View the executed Notebook](AI240_Final_Project_Machine_Failure.ipynb)
- [Run the Notebook in Google Colab](https://colab.research.google.com/github/DenisSamitov/AI240-Final-Project/blob/main/AI240_Final_Project_Machine_Failure.ipynb)

## Files
- `AI240_Final_Project_Machine_Failure.ipynb`: implementation and executed outputs, including figures.
- `ai4i2020.csv`: unmodified source dataset.
- `requirements.txt`: dependencies for running outside Colab.


## Dataset and attribution
AI4I 2020 Predictive Maintenance Dataset [Dataset]. (2020). UCI Machine Learning Repository. https://doi.org/10.24432/C5HS5C.


Source: https://archive.ics.uci.edu/dataset/601/ai4i  
Download: https://archive.ics.uci.edu/static/public/601/ai4i%2B2020%2Bpredictive%2Bmaintenance%2Bdataset.zip  
License: Creative Commons Attribution 4.0 International, https://creativecommons.org/licenses/by/4.0/


The data are synthetic. The original CSV has 10,000 rows and 14 columns. The experiment uses six predictors. It excludes UDI, Product ID and the five failure-mode labels TWF, HDF, PWF, OSF and RNF.


## Algorithms and libraries
Logistic Regression, Decision Tree and a majority-class baseline. Python, pandas, NumPy, matplotlib, seaborn and scikit-learn.


## Reproducible workflow
1. In Colab, upload the Notebook or open the working link above.
2. Choose a standard CPU runtime. No paid GPU, Drive mount, API key or workplace access is required.
3. Run all cells in order. The Notebook uses the adjacent CSV if present, otherwise downloads the official UCI archive.
4. Review the displayed results. Running the Notebook creates a `project_outputs/` directory containing figures, metrics, predictions and summaries.


The notebook uses seed 42, a stratified 80/20 train/test split and five-fold training-only cross-validation with F1 scoring. Pipelines fit preprocessing inside training folds. Parameters and the default decision threshold do not depend on test outcomes.


## Verified test results


| Model | Accuracy | Precision | Recall | F1 | False positives | False negatives |
|---|---:|---:|---:|---:|---:|---:|
| Majority baseline | 96.60% | 0.00% | 0.00% | 0.000 | 0 | 68 |
| Logistic Regression | 82.45% | 14.18% | 82.35% | 0.242 | 339 | 12 |
| Decision Tree | 96.65% | 50.49% | 76.47% | 0.608 | 51 | 16 |


The test set contains 2,000 observations, including 68 failures. Failure is class 1. Precision for a model that never predicts failure is set to zero using `zero_division=0`.


Both a Colab execution with scikit-learn 1.6.1 and an independent execution with scikit-learn 1.8.0 produced the same model selection and test results. The included portable Notebook records the independent execution. Each run generates environment details and the dataset hash in `project_outputs/environment.json`.


## Interpretation and limits
The tree gives higher F1 and precision on this split. Logistic Regression detects four additional failures but produces 288 more false alarms. No error-cost model establishes an operational winner. Synthetic data, one holdout split and the absence of chronological or equipment-level validation limit generalization. The label represents failure at an observation and does not specify time to a future failure.

## AI assistance

I used AI to review the project, refine code comments, and help check that the notebook ran successfully. I completed the rest of the project work myself.

## References
- UCI dataset and license above.
- https://scikit-learn.org/stable/modules/compose.html
- https://scikit-learn.org/stable/modules/cross_validation.html
- https://scikit-learn.org/stable/modules/model_evaluation.html
- https://bc.instructure.com/courses/2732140/assignments/40882189
- https://bc.instructure.com/courses/2732140/pages/instructions-for-final-project-presentation-slash-walkthrough

