### Description About the ICP:<br>
This ICP is all about the implementation of the basic LSTM (Long Short-Term Memory network) model for time series data.

### Objective:<br>
The main objective of this assignment is to implement an LSTM model with a time series dataset and find the accuracy of it & predict the future information based on the present data.

### Design Implementation:<br>
Initially, Imported all the required libraries to build the model.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_12/Documents/1.png)<br>

1. For this task, We have considered the Airline passengers series data.<br>
Forcasting the number of passengers next month using the number of passengers (in units of thousands) of current month.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_12/Documents/2.png)<br>

2. The below plot shows the data of the number of passengers with respect to the time on x-axis.<br>
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_12/Documents/3.png)<br>

3. LSTMs are sensitive to the scale of the input data, specifically when the sigmoid (default) or tanh activation functions are used. It can be a good practice to rescale the data to the range of 0-to-1, also called normalizing. We can easily normalize the dataset using the MinMaxScaler preprocessing class from the scikit-learn library.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_12/Documents/4.png)<br>

4. In the next step, splitted the whole data into 2 parts i.e Training and Testing data.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_12/Documents/5.png)<br>

5. Defined a simple function to convert our single column of data into a two-column dataset: the first column containing this month’s (t) passenger count and the second column containing next month’s (t+1) passenger count, to be predicted.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_12/Documents/6.png)<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_12/Documents/7.png)<br>

6. Built a simple LSTM model on training data. The LSTM architecture here consists of a. One input layer b. Two LSTM layer of 4 blocks c. Dropout values
d. One Dense layer to produce a single output e. Use MSE as loss function<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_12/Documents/8.png)<br>

7. Summary() function will give the information about the model.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_12/Documents/9.png)<br>

8. Started training the model by calling model.fit() method. We could see that accuracy on the training set and validation set at each epoch. <br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_12/Documents/10.png)<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_12/Documents/11.png)<br>

9. Predicted the results on test data with the model and observed that the RMSE on test data set is 104.60 as below.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_12/Documents/12.png)<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_12/Documents/13.png)<br>

10. Plotted the time series graph which has both train set and predicted test set values on y-axis and months on x-axis.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_12/Documents/14.png)<br>

#### Video Link: https://youtu.be/CnP9Dlqgykc<br>

#### Conclusion:<br>

In this ICP, I have learned how LSTM's can be build and the same can be sued for sequence predictions like time series data.
Also learned the difference between RNN's and LSTM's and their application.

Also I have understood how we can prepare the time series data for training the Long short term memory(LSTM's) models






