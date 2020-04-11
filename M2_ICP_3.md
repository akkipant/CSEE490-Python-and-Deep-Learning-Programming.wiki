# Introduction
In this ICP we learnt how to preform Word Embedding.

# Objective
Here are the list of Questions:
1.	In the code provided there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run
2.	Add embedding layer to the model, did you experience any improvement?
3.	Apply the code on 20_newsgroup data set we worked in the previous classes.

# Approach/ Methodology

## Question 1 + Bonus

### Code
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_3/Documentation/Q1_Code.png?raw=true)

### Brief Explanation
1.	In the provided code the first error was the number of input dimensions which is 2000.
2.	The next error was the dimension of output layer, which should be equal to 2.
3.	The last error is the activation function for the output layer which was softmax but it should have been sigmoid.
4.	I plotted the graphs next for the training and validation.
5.	Predicted the value for a random datapoint which came out correct.
6.	Next, I displayed the TensorBoard which was the third bonus.

### Output
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_3/Documentation/Q1_Output1.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_3/Documentation/Q1_Output2.png?raw=true)

## Question 2

### Code
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_3/Documentation/Q2_Code.png?raw=true)

### Brief Explanation
1.	Added an embedding layer and a flattened layer.
2.	Next, I changed the output dimensions.

### Output
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_3/Documentation/Q2_Output.png?raw=true)

## Question 3

### Code
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_3/Documentation/Q3_Code.png?raw=true)

### Brief Explanation
1.	A loaded dataset with only 2 limited categories, I did this to get better accuracy because with the model this simple we won't get good accuracy.
2.	Everything else is the same as Q2.

### Output
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_3/Documentation/Q3_Output.png?raw=true)

# Conclusion
We found how to implement word embedding.

## [Youtube Link](https://youtu.be/GFPC5LOmzxA)