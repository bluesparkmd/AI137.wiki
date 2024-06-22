Confusion Matrix

![Basic-Confusion-matrix](https://github.com/bluesparkmd/AI137/assets/171277254/cf2ebce2-7d0d-4c9f-b441-a5be0be5a6c8)

The actual values on the top are what the patient has.
For example patient has covid or does not have covid
This is also called the target variable in the ML world
The predicted values on the left are the test results. For example the swab you do at home to check if you have covid.
The simple home covid test is either positive or negative. 

Let start with a simple generic example
True Positive (TP) = 60, test was positive and the patient had the disease.

True Negative (TN) = 100, test was negative and the patient did not have the disease

False Positive (FP) = 20, the test was positive but the patient did not have the disease

False Negative (FN) = 20, the test was negative but the patient had the disease


Accuracy = correct classification/total cases = TP+TN/(TP+TN+FP+FN)= 0.8
Recall = Sensitivity = Tested positive for disease and have the disease/Total that have the disease = TP/(TP+FN)= 0.75
Specificity = Tested neg and don't have the disease/Total that don't have the disease = TN/(TN+FP) = 0.83
Precision = Total that tested positive and have the disease/total that tested positive = TP/(TP+FP) = 0.75









