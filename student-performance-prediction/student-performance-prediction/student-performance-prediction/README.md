# Student Academic Performance Prediction

Predicting students' final exam scores with Simple and Multiple Linear Regression, and identifying the factors that matter most.

Authors: Rayan Nidal Al-Hawamdeh and Malak Ibrahim Al-Miqdadi (Jadara University)

## Dataset
[Student Performance Factors](https://www.kaggle.com/datasets/lainguyn123/student-performance-factors) (Kaggle): 6,607 records and 20 columns (19 input features and the target `Exam_Score`). The dataset appears to be synthetic. `data/clean_student_data.csv` is the cleaned and encoded version (6,606 records).

## Method
- Removed one invalid record (score 101); filled missing categorical values with the mode (computed on the training set only).
- Encoded categories as ordered numbers (Low = 0, Medium = 1, High = 2) and binary 0/1.
- 80/20 train/test split (`random_state=42`).
- Models: Simple Linear Regression (Attendance, Hours_Studied) and Multiple Linear Regression (19 features).
- Feature importance: standardized coefficients and permutation importance.

## Results (test set)
| Model | MAE | RMSE | R² |
|---|---|---|---|
| Simple (Attendance) | 2.067 | 2.903 | 0.363 |
| Simple (Hours_Studied) | 2.419 | 3.156 | 0.247 |
| Multiple (all 19 features) | 0.410 | 1.518 | 0.826 |

Attendance and hours studied are the most influential factors. Sleep hours, gender and school type have almost no effect.

## Files
- `Student_Performance_Project_Final.ipynb`: full analysis (run on Google Colab)
- `report/`: written report (Word and PDF)
- `figures/`: EDA and result plots
- `data/`: cleaned dataset

## Run
`pip install -r requirements.txt`, then run the notebook top to bottom.
