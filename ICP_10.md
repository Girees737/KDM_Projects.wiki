## Name : Gireesh Kumar Muppalla<br>
## Email : gmg3b@umsystem.edu<br>
## Software Required
Python, Colab, Jupyter Notebook<br>
## Summary
In this lesson, I have understood how we can preprocess the text using pandas library with respect to sentiment analysis, the sampling techniques when the class distribution is imbalanced, extracting features using count vectorizer and inverse document frequency of sklearn library. Also learnt how we can leverage deep leaning for building the classification models on the text data.

## Implementation:<br>

### Task-1 : To run the given source code and explanation<br>

1. Loaded the required libraries and downloaded the data<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/1_1.PNG)<br>

2. Read the downloaded data from the above step and dropped the unnecessary columns as below.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/1_2.PNG)<br>

3. calculated the polarity based on the rating column.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/1_3.PNG)

4. Plotted the count distribution of each sentiment using seaborn library as below.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/1_4.PNG)<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/1_5.PNG)

5. As the positive samples are more, selected only top 8000 samples of positives to overcome imbalancing problem.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/1_6.PNG)

6. Oversampled the the minority classes like neutral and negative to 8000 samples with replacement.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/1_7.PNG)

7. Defined a method to clean all the text data for stopwords, case to lower and to remove strings from the data and applied on the text.<br> 

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/1_8.PNG)

8. One hot encoded the output labels for fitting the data to neural networks.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/1_9.PNG)

9. Splitted the text data into 70 percent as train data and 30 percent as test data.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/1_10.PNG)

10. Applied the count vectorizer and fitted IDF on treain data and transformed test data on the IDF object fitted on train data to prevent the data leakage.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/1_11.PNG)<br>

11. Defined the sequential deep neural network with one input layer, 2 hidden layers and one output layer using tensorflow library.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/1_12.PNG)

12. Fitted the data to deep neural network model with training parameters like batch size of 256 epochs of 100 samples and evaluated the model on test data as below.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/1_13.PNG)<br>

### Task -2 : Change in parameters and to observe its change in performance with respect to original model parameters.<br>

#### a. Change in train test ratio.<br>

1. I have changed the train test ration to 77:25 and observed that slight change in accuracy on test data as below.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/2_a_1.PNG)

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/2_a_2.PNG)

#### b. Change in no of layers in deep neural network. <br>

2. Added the new layer with 1400 neurons in the hidden layer and haven't seen much difference in the accuracy as it was 92% which is close to the one from original parameters.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/2_b_1.PNG)

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/2_b_2.PNG)

3. Removed the hidden layer and haven't observed much difference in the accuracy as it was 92% which is close to the one from original parameters.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/2_b_3.PNG)

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/2_b_4.PNG)

#### c. To change the drop out ratio.<br>

4. I have changed the drop out ratio which is a regularization technique to 0.35 from 0.60 and have seen that accuracy decreased to 0.91.<br>
 
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/2_c_1.PNG)

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/2_c_2.PNG)

#### d. To reduce the sample size of minority samples while over sampling.<br>

5. Reduced the no. of samples of neutral and Negative feedbacks to oversample to 4000 with replacement using pandas library which is 4000 less than the majority class and observed that accuracy has fallen to 0.85. This is because when we oversample with replacements, it might have overfit with samples created on train data.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/2_d_1.PNG)

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/2_d_2.PNG)

#### e. To change in batch size while training the data

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/2_e_1.PNG)

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/2_e_2.PNG)

#### f. Comparison table with original parameters

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_10/Documentation/f.PNG)

