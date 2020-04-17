# Introduction
In this ICP we learned how to do convolution in neural networks and how to save from overfitting.

# Objective
Here is the list of Questions:
1.	Define a model as per the instructions and observe the change in accuracy.
2.	Use the model to do a prediction for the test dataset.
3.	Plot the loss and accuracy for the training.

# Approach/ Methodology

## Question 1 + 3 + Bonus

### Code
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_4/Documentation/modelDefine.png?raw=true)

![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_4/Documentation/ModelSavePlot_ICP.png?raw=true)

### Brief Explanation
1.	Here I have defined the model as per the given instructions.
2.	Then I have trained my model on the CIFAR-10 dataset.
3.	I have saved the model training history for the model into a history variable.
4.	Then I have saved my model as a .h5 file that I have loaded later for doing predictions.
5.	Then I have plotted the accuracy and loss curve for the training which shows how adding dropouts helps us from overfitting.

### Output
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_4/Documentation/modelSummary.png?raw=true)

![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_4/Documentation/modelTraining.png?raw=true)


![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_4/Documentation/ModelPlot_ICP.png?raw=true)

## Question 2

### Code
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_4/Documentation/modelLoadPredict.png?raw=true)

### Brief Explanation
1.	First I have loaded the .h5 model using load_model and then used it to do predictions.
2.	I have plotted the first 4 images of the X_test using the matplotlib.pyplot.

### Output
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_4/Documentation/first4.png?raw=true)

![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/M2_ICP_4/Documentation/Prediction.png?raw=true)

# Conclusion
We learned how to create a CNN model and how it helps in better classification.

## [Youtube Link](https://youtu.be/C7mJy4fuBsY)