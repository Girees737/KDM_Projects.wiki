## Summary: In this lesson, I have learn how the feature extraction techniques like CountVectorizer, TF vectorizer, IDF Vectorizer, TFIDF vectorizer, N-Grams can be implemented in PySpark. Understood and compared the similar functionalities of sklearn of python library.

## Tools: 
 Colab and Jupyter Notebook

## Libraries:
Python, PySpark, Sklearn, nltk, pandas

## Implementation:

1. To read different domain text files and perform the following tasks.

a. Find out the top10 TF-IDF words for the above input.
b. Find out the top10 TF-IDF words for the lemmatized input
c. Find out the top10TF-IDF words for the n-gram based input.

2. To write a simple spark program to read a dataset and find the W2V similar words (words with higher cosine similarity) for the Top10 TF-IDF Words.

a. To Try without NLP
b. To Try with Lemmatization
c. To Try with NGrams

## Task-1:
1. Created the spark session as below.

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/session_file_read.PNG)

2. Created the text file of news, sports, shopping, entertainment, science_tech.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/Libs_loaded.PNG)

3. Loaded the above text files data and created the the dataframe for the same.<br>

4. Extracted the features from the above dataframe using TFIDF vectorizer without preprocessing and extracted top 10 TFIDF vectors based on their score.<br>
5. Applied lemmatization on the raw text and fitted to TFIDF vectorizer after preprocessing and extracted top 10 TFIDF vectors based on their score.<br>
6. Given the ngram range as a parameter in TFIDF vectorizer and extracted vectors for ngrams and got top 10 vectors based on their score.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/fitted_tfidf.PNG)

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/sports_tfidf.PNG)

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/tfidf_science_tech.PNG)

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/tfidf_shopping.PNG)

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/entertainment_tfidf.PNG)

### Top 10 TFIDF Vectors on lemmatized text<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/b_temmetaization.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/b_leeme_called.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/b_tfidf_fitted.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/b_tfidf_sports.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/b_science_tech_tfidf.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/b_ent_shopping.PNG)

### Top 10 TFIDF vectors on N-grams<br>
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/c_ngrams_sports.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/c_science_tec_shoping.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/c_ent.PNG)

## Taks-2: <br>

1. Created the data and made spark dataframe and visualized as below.
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/created_pandasdataframe.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/created_pandasdataframe2.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/2_visualize_df.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/2_vectores_of_input_text.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/similarity_of_tfidfword.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/2_similarity_of_tfidfword2.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/2_similarity_of_tfidfword3.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/synonyms_lemma1_sports.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/2_similarity_of_tfidfword2_lemma.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/2_similarity_of_tfidfword_lemma3.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/2_similarity_of_tfidfword_lemma4.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/2_similarity_of_tfidfword_lemma5.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/2_similarity_of_tfidfword_lemma6.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/2_created_bigrams_on_lemme.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/bigrams_word2vecshow.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/bigrams_word2vec_tfidf.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_5/Documentation/2_bigrams_word2vec2.PNG)


