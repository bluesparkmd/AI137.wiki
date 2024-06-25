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

False Positive (FP) = Type 1 Error= 20, the test was positive but the patient did not have the disease

False Negative (FN) = Type 2 Error = 20, the test was negative but the patient had the disease


Accuracy = correct classification/total cases = TP+TN/(TP+TN+FP+FN)= 0.8
Accuracy is only useful if you don't have class imbalance. 

Recall = Sensitivity = Tested positive for disease and have the disease/Total that have the disease = TP/(TP+FN)= 0.75

Specificity = Tested neg and don't have the disease/Total that don't have the disease = TN/(TN+FP) = 0.83

Precision = Positive Predictive Value = Total that tested positive and have the disease/total that tested positive = TP/(TP+FP) = 0.75

Precision is important when you are more worried about false positives. For example taking a patient to the OR for appendicitis but you find in the OR the appendix is normal. Typically we will use a very precise test or very specific test before going to the OR like a CT scan. High precision is also need in consumer applications such as music recommendation. Too many false positives may cause you to leave the app. You are not too worried if you leave some songs out, but the songs that are displayed should be good choices. High precision is also need for a email spam filter. 

Sensitivity is often important in health care. You maybe worried about missing cases so you try to keep your false negative low. However you also need to avoid trying to catch all the cases and then have a high number of false positives that will drop your specificity and Precision. Think about the boy that cried wolf all the time. Sensitivity would be high, but specificity and precision would be quite low, especially if there are very few wolves. This is often the case in medicine. There are very few that have the actual disease such as appendicitis vs the number of people that complain about abdominal pain. 

In practice, when we try to increase the precision (PPV) of our model, the recall(sensitivity) goes down, and vice-versa. 


The F1-score captures both the trends in a single value. This is better in case which you have class imbalance which is common in medicine. 
F1-score is a harmonic mean of precision (PPV) and Recall(sensitivity), and so it gives a combined idea about these two metrics. It is maximum when Precision is equal to Recall or PPV is equal to Sensitivity. 

F1 score = 2 * [(precision) * (recall)]/( Precision+recall)=2*PPV*sens/(PPV+sens)

Example above:
F1 = 0.75



