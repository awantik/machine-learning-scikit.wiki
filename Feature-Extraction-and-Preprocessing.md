**So far, we have played around with simple numeric explanatory variables, such as the diameter of a pizza. Many machine learning problems require learning from observations of categorical/qualitative variables, text, or images.**

##Extracting features from categorical variables
* Many machine learning problems have categorical, or nominal, rather than continuous features. For example, an application that predicts a job's salary based on its description might use categorical features such as the job's location. 
* Categorical variables are commonly encoded using **one-of-K** or **one-hot** encoding, in which the explanatory variable is encoded using one binary feature for each of the variable's possible values.

***

* Let's assume that our model has a city explanatory variable that can take one of three values: New York, San Francisco, or Chapel Hill. 
* One-hot encoding represents this explanatory variable using one binary feature for each of the three possible cities.

***

###Extracting features from text

* **The bag-of-words representation** Bag-of-words can be thought of as an extension to one-hot encoding. 
    - It creates one feature for each word of interest in the text. 
    - The bag-of-words model is motivated by the intuition that documents containing similar words often have similar meanings. 
    - The bag-of-words model can be used effectively for document classification and retrieval despite the limited information that it encodes.

> **Jargon Alert**
> Corpus - Collection of documents
> Vocabulary - Unique words of corpus
> Dimension - The number of elements that comprise a feature vector is called the vector's dimension. A dictionary maps the
> vocabulary to indices in the feature vector.

* Assume that we are using a corpus of news articles instead of our toy corpus.
* Our dictionary may now have hundreds of thousands of unique words instead of only twelve. 
* The feature vectors representing the articles will each have hundreds of thousands of elements, and many of the elements will be zero. 
* Most sports articles will not have any of the words particular to finance articles and most culture articles will not have any of the words particular to articles about finance. 
* High-dimensional feature vectors that have many zero-valued elements are called sparse vectors. 

####Problems
* The first problem is that high-dimensional vectors require more memory than smaller vectors.
* The second problem is known as the curse of dimensionality, or the Hughes effect. As the feature space's dimensionality increases, more training data is required to ensure that there are enough training instances with each combination of the
feature's values. If there are insufficient training instances for a feature, the algorithm may overfit noise in the training data and fail to generalize.

###Stop-word filtering
Remove words that are common to most of the documents in the corpus. These words, called stop words, include determiners such as the, a, and an; auxiliary verbs such as do, be, and will; and prepositions such as on, around, and beneath.


###Stemming and lemmatization
* Number of stop words may be limited. 
* Stemming & Lemmatization are techniques to reduce further dimension.
* Stemming and lemmatization are two strategies to condense inflected and derived forms of a
word into a single feature. junps & junping into jump.

corpus = [
'I am gathering ingredients for the sandwich.',
'There were many wizards at the gathering.'
]

* In the first sentence gathering is a verb, and its lemma is gather. 
* In the second sentence gathering is a noun, and its lemma is gathering. 
* We will use the Natural Language Tool Kit (NTLK) to stem and lemmatize the corpus.


