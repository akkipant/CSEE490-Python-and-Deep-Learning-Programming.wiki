# Introduction
In this ICP we learnt how to preform DeepLearning Programming using Keras for MINST.



# Objective
Here are the list of Questions:
1.	Using the history object in the source code, plot the loss and accuracy for both training data and validation data.
2.	Plot one of the images in the test data, and then do inferencing to check what is the prediction of the model on that single image in the test data
3.	We had used 2 hidden layers and ReLU activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens
4.	Run the same code without scaling the images, how the accuracy changes

# Approach/ Methodology

## Question 1

### Code
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_2/Documentation/Q1_Code.png?raw=true)

### Brief Explanation
1.	First we load the MINST Dataset using Keras
2.	The flattening the image into a linear array instead of 2D.
3.	Scaling the int values into float and getting value between 0-1.
4.	Converting the given labels from class to binary matrix. Example: If we have a label matrix[0,2,1] then it will return [1, 0, 0], [0, 0, 1], [0, 1, 0]
5.	Next we define the Neural network and Hyper-parameters.
6.	Next we run the training of the network using fit().
7.	Next use the training history to plot a graph for Accuracy and loss against Epochs.

### Output
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_2/Documentation/Q1_Output.png?raw=true)

This is the accuracy and loss on the test dataset.

![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_2/Documentation/Q1_Plot.png?raw=true)

This is the plot for the training and validation.

## Question 2

### Code
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_2/Documentation/Q2_Code.png?raw=true)

### Brief Explanation
1.	Here everything is same as the previous part
2.	In the end we pick any image from the the dataset and try to pass it through the model and predict the value.
3.	Use plot to plot the image of the number and print the predicted value on the console.

### Output
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_2/Documentation/Q2_Output.png?raw=true)

This is the accuracy and loss on the test dataset. It also shows the value predicted by the model.

![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_2/Documentation/Q2_Test.png?raw=true)

This is the image for which we did the prediction test.

## Question 3

### Code
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_2/Documentation/Q3_Code.png?raw=true)

### Brief Explanation
1.	First I changed the activation function to TanH and got about the same accuracy and loss as we got for ReLU
2.	Then I added one more layer to the model which increased the accuracy significantly.

### Output
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_2/Documentation/Q3_Output_NoAdd.png?raw=true)

Output for the code with just changing the Activation Function.

![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_2/Documentation/Q3_Plot_NoAdd.png?raw=true)

This is the plot we got by just changing the activation function.

![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_2/Documentation/Q3_Output_AddLayer.png?raw=true)

Output for the code after adding a layer.

![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_2/Documentation/Q3_Plot_AddLayer.png?raw=true)

This is the plot we got by adding one more layer to the model.

## Question 4 (Bonus)

### Code
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_2/Documentation/Q4_Code.png?raw=true)

### Brief Explanation
1.	Here everything is same as the previous parts.
2.	We just didn't change the values to float or scaled them.
3.	Our Accuracy went down when compared to the scaled data.

### Output
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_2/Documentation/Q4_Output.png?raw=true)

This is the accuracy and loss on the test dataset it shows that the training suffers when no scaling is preformed.

![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_2/Documentation/Q4_Plot.png?raw=true)

This is the for training of non-scaled images.


# Conclusion
We found how to load model from keras, process it and then train a model on it.

## [Youtube Link](https://youtu.be/1d4-VHUN-tk)