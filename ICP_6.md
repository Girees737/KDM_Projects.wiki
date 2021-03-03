### ICP-3<br>
Name: Gireesh Kumar Muppalla<br>
Email: gmg3b@umkc.edu

### Softwares Required:<br>
Jupyter Notebook, Python

### Tasks:<br>
1. Download the data and source code from the following link and make sure the source code is running at your end:https://umkc.box.com/s/yatsidy8xqg3qwo9gm6ao03dvq4vjnjg<br>
2. Run the source code multiple times (7 to 10timesminimum) and in each of these runs do the following:<br>
a. Pick 3 hyperparameters and change their values (you may need to find the allowable values for those hyper parameters). Note once you picked the 3 hyperparameters you need to use them for all the other runs but only need to change the values. <br>
b. Find the coherence score and record it.<br>
c. show your pyLDAvis visualization.<br>
3. Write down thecoherence scores, the 3 hyperparameters and their values, and compare them with each other and with the base line source code values (coherence score = 0.423).<br>
4. Justify your selection of 3 hyperparameters and their respective values in each of these runs. <br>
5. In your opinion, for each of these 3 hyperparameters what is the best value and why ?  <br>

### Implementation: <br>

1. Installed the required libraries to perform LDA.
2. Selected 7 set of hyperparameters for 7 runs.
3. Ran them for each time and observed their coherence scores, similarities and LDA plot.

#### With given hyperparameters num_topics = 7, passes=22, alpha='auto':<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/installed_libs.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/vectors.PNG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/saved_lda_model_and_topics.PNG)
##### LDA Plot:<br>
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/given_task_plot.PNG)

#### With hyperparameters num_topics = 5, passes=18, alpha=0.1:<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/step%201%20lda.JPG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/step%201%20lda%201.JPG)
##### LDA Plot:<br>
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/steps_plot.PNG)

#### With hyperparameters num_topics = 8, passes=20, alpha='symmetric':<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/task%201%20lda.JPG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/task%203-1%20lda%201.JPG)
##### Coherence score:<br>
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/task%203%20-2%20coherence%20score.JPG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/task%203-3%20similairty%20reviews.JPG)
##### LDA Plot:<br>
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/task%203-1%20plot.PNG)

#### With hyperparameters num_topics = 4, passes=22, alpha='auto':<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/task%204-1%20lda.JPG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/task%204-1%20lda%201.JPG)
##### Coherence score:<br>
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/task%204-2%20coherence%20score.JPG)
##### LDA Plot:<br>
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/task%204-1%20plot.JPG)

#### With hyperparameters num_topics = 3, passes=10, alpha=0.01:<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/task%205-1%20lda.JPG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/task%205-1%20lda%201.JPG)
##### Coherence score:<br>
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/task%205-2%20coherence%20score.JPG)
##### LDA Plot:<br>
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/task%205-1%20plot.JPG)

#### With hyperparameters num_topics = 10, passes=15, alpha='symmetric':<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/task%206-1%20lda.JPG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/task%206-1%20lda%201.JPG)
##### Coherence score:<br>
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/task%206-2%20coherence%20score.JPG)
##### LDA Plot:<br>
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/task%206-1%20plot.JPG)

#### With hyperparameters num_topics = 8, passes=20, alpha='auto':<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/task%207-1%20lda.JPG)
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/task%207-2%20lda1.JPG)
##### Coherence score:<br>
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_6/Documentation/task%207-3%20coherence.JPG)

### Justification of selection of 3 hyperparameters and their respective values in each of these runs. <br>
I have selected the different ranges of topics in a way that they are most dissimilar to each other.

### In your opinion, for each of these 3 hyperparameters what is the best value and why ?  <br>
As per the observation, the one with 5 topics seems the best hyperparameter for the given text as the most of the topics are non overlapping and dissimiliar.


