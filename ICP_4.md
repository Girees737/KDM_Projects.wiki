## Summary of what I have learned:

In this lesson, I have learn the concepts of Spark and its significance of its usage in real world big data propblems.

I have also understood the difference between dataframes in pandas and RDD's in apsark scale and its logical way of storing the data.
I have learnt the actions like first, show, take, count, describe etc and transformations like map, flatmap, filtermap, SortBykey etc which will be applied on dataframes and RRD's.
Importantly, How we can make use of Hadoop spark for unstructured data like text.

### IDE's Used:
JupyterNotebook, Colab

### Programming Languages:
Python, Java(In the background)

### Libraries:
PySpark

### Aim: 
1. To apply atleast 3 spark transformations on a given dataset
1. To apply atleast 3 spark actions on a given dataset

### Implimentation:

1. Imported the required libraries, set the Java and spark home for pyspark reference in the background and created a spark session. <br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_4/Documentation/Libraries_session.PNG)

2. Loaded the csv data as spark dataframe.<br>

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_4/Documentation/Reading_visulaizing.PNG)

#### Transformations:
##### 1. Map
Applied it on the tenure column with 2 multiplication and it just duplicated the value  and returned the series of map values. Have printed only the top 5 values for our flexibility.<br>
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_4/Documentation/Trans_Map.PNG)

##### 2. FlatMap
Applied it on the tenure column with 2 multiplication and it just double the value and returned output multiplied by 2. Have printed only the top 5 values for our flexibility.<br>
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_4/Documentation/Trans_Flat_Map.PNG)

##### 3. Filter
Applied it on a tenure column to filter the dataframe records who tenure is greater than 30 and visualized the first 3 records.<br>
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_4/Documentation/Trans_Filter.PNG)

##### 4. OrderBy
Printed the dataframe with order by tenure.<br>
![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_4/Documentation/TRans_Orderby.PNG)

#### Actions:
1. Count : To get the no. of dataframe records
2. Agg : To aggregate on a numerical column

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_4/Documentation/Actions_Count_agg.PNG)

3. First : To pick the first record of the spark dataframe
4. Take<br> : To take the n records of the spark dataframe

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_4/Documentation/Actions_First_Take.PNG)

### Data Wrangling:

![](https://github.com/Girees737/KDM_Projects/blob/master/ICP_4/Documentation/Data_Wrangling.PNG)

### Implementation Video Link:

[![IMAGE ALT TEXT](https://github.com/Girees737/KDM_Projects/blob/master/ICP_4/Documentation/Libraries_session.PNG)](https://youtu.be/95hPai2SJqc "ICP_4 Task")

