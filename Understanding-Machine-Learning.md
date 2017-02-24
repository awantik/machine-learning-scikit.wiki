###Major Categories
* Supervised
* Unsupervised
* Semi-supervised

###Machine learning tasks
* Regression
* Classification
* Clustering 
* Dimensionality reduction

###Train & Test Data
* Over-fitting - Memorization
* Under-fitting - Generalization

##Performance measures for Supervised Machine Learning 
* There are two fundamental causes of prediction error: a model's bias and its variance.

###Bias
* A model with a high bias will produce similar errors for an input regardless of the training set it was trained with; the model biases its own assumptions about the real relationship over the relationship demonstrated in the training data.
* A model with high bias is inflexible.
* Under-fitting

###Variance
*  A model with high variance, conversely, will produce different errors for an input depending on the training set that it was trained with. 
*  A model with high variance may be so flexible that it models the noise in the training set.
*  A model with high variance over-fits the training data

**Ideally, a model will have both low bias and variance, but efforts to decrease one will frequently increase the other. This is known as the bias-variance trade-off.**

##Performance measures for Unsupervised Machine Learning
###Accuracy
* Accuracy, or the fraction of instances that were classified correctly, is an intuitive measure of the program's performance. 
* While accuracy does measure the program's performance, it does not differentiate between malignant tumors that were classified as being benign, and benign tumors that were classified as being malignant. 
* In some applications, the costs associated with all types of errors may be the same. 
* In this problem, however, failing to identify malignant tumors is likely to be a more severe error than mistakenly classifying benign tumors as being malignant.

* True Positive  - Correct Prediction 
* False Positive - Incorrect Prediction
* True Negative - Correct Prediction
* False Negative - Incorrect Prediction

* ACC = ( TP + TN ) / ( TP + TN + FP + FN )

* Precision is the fraction of the tumors that were predicted to be malignant that are actually malignant. Precision is calculated with the following formula: 
  P = TP / (TP + FP)

* Recall is the fraction of malignant tumors that the system identified. Recall is calculated with the following formula: 
  R = TP / (TP + FN)

The precision and recall measures could reveal that a classifier with impressive accuracy actually fails to detect. 