# CAU_AID_Class
## KNN Iris Classifier
This project demonstrates a K-Nearest Neighbors (KNN) classifier for the Iris dataset. The application allows users to:
Tune the hyperparameter `k` (number of neighbors).
Evaluate the model's performance (accuracy and balanced accuracy).
Predict the iris species based on user-provided input.
### Features
Hyperparameter tuning for KNN (`k` selection).
Model training and evaluation.
Console-based user input for custom predictions.
Performance metrics: Accuracy and Balanced Accuracy.
### Requirements
Ensure you have the following installed:
Python 3.x
pandas
scikit-learn
### Setup
Clone the repository:
```bash
   git clone https://github.com/yourusername/CAU-AID-Class.git
   ```
Navigate to the project directory:
```bash
   cd CAU-AID-Class
   ```
Install required libraries:
```bash
   pip install pandas scikit-learn
   ```
Ensure the `iris.csv` dataset is available in the project directory.

### Usage
Run the script:
```bash
   python knn\_iris\_classifier.py
   ```
Enter the number of neighbors (`k`) when prompted.
View the model's accuracy and balanced accuracy in the console.
Input `sepal.length` and `petal.length` in the format `value1,value2` to predict the iris species.
### Example
Console Interaction:
```
Enter the number of neighbors (k) for KNN: 3
Model Accuracy: 0.96
Balanced Accuracy: 0.95
Enter the sepal.length and petal.length for the iris in the format 'sepal\_length,petal\_length': 5.1,1.8
Predicted Label: Virginica
```
### Notes
Ensure that the input for predictions is numeric and follows the correct format (```value1, value2```).
Modify the dataset loading path in the script if necessary.
### License
This project is licensed under the MIT License.
---
### Author
Developed by Jo HwiJun
