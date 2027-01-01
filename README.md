# Elevvo Machine Learning Internship

Six machine learning projects I completed during the Elevvo Pathways Machine Learning Internship, using Python and scikit-learn.

| Project | Model | Main result on test data |
|---|---|---|
| [Smartphone activity recognition](Task_4_Smartphone_Activity_Recognition.ipynb) | Random Forest | 92.6% accuracy |
| [Loan approval prediction](Task_4_Loan_Approval_Prediction.ipynb) | Decision Tree | 96.8% accuracy |
| [Forest cover classification](Task_3_Forest_Cover_Classification.ipynb) | Decision Tree | 76.8% accuracy |
| [Online shopping purchase prediction](Task_3_Online_Shopping_Purchase_Prediction.ipynb) | Decision Tree | Found 86.6% of purchases |
| [Customer segmentation](Task_2_Customer_Segmentation.ipynb) | K-Means | Five customer groups |
| [Student score prediction](Task_1_Student_Score_Prediction.ipynb) | Linear Regression | R² = 0.232 |

## Smartphone activity recognition

Recognises six activities from phone motion-sensor data. It was tested on people who were not in the training data. It has [its own repository](https://github.com/rawdaabdallah/smartphone-activity-recognition) with more detail.

## Loan approval prediction

Predicts whether a loan application is approved, using 4,269 applications. Precision was 98.3%, recall 96.6% and F1-score 97.4%.

## Forest cover classification

Predicts one of seven forest types from environmental data, using a sample of 30,000 records. Forest types with fewer examples were harder to predict.

![Most important features for forest cover](images/forest_features.png)

## Online shopping purchase prediction

Predicts whether a website visit ends in a purchase. Most visits do not, so accuracy alone is misleading:

| Model | Accuracy | Purchases found (recall) | Precision |
|---|---|---|---|
| Baseline: always "no purchase" | 84.4% | 0% | 0% |
| Decision Tree | 83.3% | 86.6% | 48.1% |

The baseline has slightly higher accuracy but never finds a purchase.

## Customer segmentation

Groups 200 mall customers by income and spending score. The elbow method helped choose five groups.

![Customer groups by income and spending score](images/customer_segments.png)

## Student score prediction

Predicts exam scores from study hours alone, with an average error of 2.45 points. The low R² shows that study hours explain only about 23% of the variation in scores.

## Run the notebooks

Open a notebook in [Google Colab](https://colab.research.google.com/) and run the cells in order. The student, loan and shopping notebooks ask you to upload a CSV file. The others download their data.

**Tools:** Python, pandas, NumPy, Matplotlib, scikit-learn, Google Colab
