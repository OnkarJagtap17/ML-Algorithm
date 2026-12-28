# Iris Flower Classification using Decision Tree

## Project Overview
This project uses a Decision Tree Classifier to predict the species of Iris flowers based on their sepal and petal measurements.

## Dataset
- Dataset: Iris Dataset (`iris.csv`)
- Total Records: 150
- Features: 4 (sepal length, sepal width, petal length, petal width)
- Target: Species (setosa, versicolor, virginica)
- Missing Values: None

## Technologies Used
- Python
- Pandas
- Scikit-learn
- Jupyter Notebook

## Steps Performed
1. Loaded and explored the Iris dataset.
2. Checked dataset shape, information, and statistical summary.
3. Encoded species labels using LabelEncoder.
4. Split the dataset into 70% training and 30% testing data.
5. Trained a Decision Tree Classifier using entropy criterion and maximum depth of 3.
6. Evaluated the model using a classification report.
7. Tested the model with new flower measurements.

## Model Performance
- Accuracy: **98%**
- Precision: 98% (weighted average)
- Recall: 98% (weighted average)
- F1-Score: 98% (weighted average)

## Sample Prediction
**Input:** `[5.1, 3.5, 1.4, 0.2]`

**Predicted Species:** `setosa`

## Conclusion
The Decision Tree Classifier achieved 98% accuracy on the test dataset and successfully classified Iris flower species based on their measurements.
