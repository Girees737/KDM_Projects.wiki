### Summary: In this lesson, I have learn how the feature extraction techniques like CountVectorizer, TF vectorizer, IDF Vectorizer, TFIDF vectorizer, N-Grams can be implemented in PySpark. Understood and compared the similar functionalities of sklearn of python library.

### Tools: 
 Colab and Jupyter Notebook

### Libraries:
Python, PySpark, Sklearn, nltk, pandas

### Implementation:

1. To read different domain text files and perform the following tasks.

a. Find out the top10 TF-IDF words for the above input.
b. Find out the top10 TF-IDF words for the lemmatized input
c. Find out the top10TF-IDF words for the n-gram based input.

2. To write a simple spark program to read a dataset and find the W2V similar words (words with higher cosine similarity) for the Top10 TF-IDF Words.

a. To Try without NLP
b. To Try with Lemmatization
c. To Try with NGrams

### Task-1:
1. Created the spark session as below.

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/session_file_read.PNG)

2. Created the text file of news, sports, shopping, entertainment, science_tech.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/Libs_loaded.PNG)

3. Loaded the above text files data and created the the dataframe for the same.<br>

4. Extracted the features from the above dataframe using TFIDF vectorizer without preprocessing and extracted top 10 TFIDF vectors based on their score.<br>
5. Applied lemmatization on the raw text and fitted to TFIDF vectorizer after preprocessing and extracted top 10 TFIDF vectors based on their score.<br>
6. Given the ngram range as a parameter in TFIDF vectorizer and extracted vectors for ngrams and got top 10 vectors based on their score.<br>

![]()

![]()

![]()

![]()
![]()
![]()
![]()
![]()
![]()
![]()
![]()






