**So far, we have played around with simple numeric explanatory variables, such as the diameter of a pizza. Many machine learning problems require learning from observations of categorical/qualitative variables, text, or images.**

###Extracting features from categorical variables
* Many machine learning problems have categorical, or nominal, rather than continuous features. For example, an application that predicts a job's salary based on its description might use categorical features such as the job's location. 
* Categorical variables are commonly encoded using **one-of-K** or **one-hot** encoding, in which the explanatory variable is encoded using one binary feature for each of the variable's possible values.

***

* Let's assume that our model has a city explanatory variable that can take one of three values: New York, San Francisco, or Chapel Hill. 
* One-hot encoding represents this explanatory variable using one binary feature for each of the three possible cities.

***