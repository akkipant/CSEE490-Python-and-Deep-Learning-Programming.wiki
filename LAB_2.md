# Introduction
In this lab assignment we focused on the basics of Deep Learning. 
The datasets used in this Assignment are:
1.	Heart Disease – Classification of Heart Diseases, UCI Machine Learning, https://www.kaggle.com/ronitf/heart-disease-uci 
2.	Natural Images – 8 Classes having daily images, Prasun Roy, https://www.kaggle.com/prasunroy/natural-images
3.	Sentiment Analysis on Movie Reviews – Contains phrases from Rotten Tomatoes, https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data


# Team Members
Ashish Pant (3)
Shufeng Li (20)

# Objective
Our objective is to use some concepts of Python such as Dictionary, Lists, Tuples, OOPs concept, web scrapping etc to solve some of the problems. Here are the list of Questions:

Q1. Build a Sequential model using keras to implement Linear Regression with any data set of your choice except the datasets being discussed in the class or used before. 
1. Show the graph on TensorBoard. 
2. Plot the loss and then change the below parameter and report your view how the result changes in each case.  

Q2. Implement *Logistic Regression on following dataset https://www.kaggle.com/ronitf/heart-disease-uci. 
1. Normalize the data before feeding it to the model 
2. Show the Loss on TensorBoard 
3. Change three hyperparameter and report how the accuracy changes 

Q3. Implement the image classification with CNN model on anyone of the following datasets. 

Q4. Implement the text classification with CNN model on the following movie reviews dataset   https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data. 

Q5. Implement the text classification with LSTM model on the following movie reviews dataset   https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data. 

Q6. Compare the results of CNN and LSTM models, for the text classification and describe, which model is best for the text classification based on your results. Tune the hyperparameters to attain good accuracy and show the results. 

Q7. Apply Autoencoders on MNIST dataset and show the encoding and decoding on a image. Make sure you document every line of the code.

# Approach/ Methodology

## Question 1

### Code
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q1/Code.png?raw=true)

### Brief Explanation
1.	Load data through boston_housing.load_data() and then process data. 
2.	Build the model. 
3.	Visualize Loss on the Tensorboard. 
4.	Change parameters and compare the result with the result of original model. 

### Output
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q1/Output.png?raw=true)
## lrate = 0.001 VS lrate = 0.005, The loss decrease sharper when lrate increase to 0.005
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q1/lr001005TB.png?raw=true)
## batch_size = 10 VS batch_size = 25, batch_size = 25 is too big for this model
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q1/bs1025TB.png?raw=true)
## optimizer=adam VS optimizer='RMSProp', both optimizer works well for this model
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q1/adamRMS.png?raw=true)
## activation = 'relu' VS activation = 'linear', both activation function works well for this model
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q1/reluLinear.png?raw=true)

## Question 2

### Code
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q2/Code.png?raw=true)

### Brief Explanation
1.	First load the dataset. 
2.	Then normalize the data. 
3.	Split the data between data and target. 
4.	Splitting data into Train and Test 
5.	Create the model. 
6.	Defined multiple hyperparameters for testing purpose. 
7.	Train the model and plot the history.  

### Output
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q2/Output.png?raw=true)
## Comparision of all the different hyperparameters, Adam preformed the best with 100epochs and 0.005 learning rate 
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q2/TensorBoard_train.png?raw=true)

## Question 3

### Code
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q3/Code1.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q3/Code2.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q3/Code3.png?raw=true)

### Brief Explanation
1.	Read images and labels from folders.
2.	Count the number of images in each class.
3.	Plot the number of images in each class.
4.	Create a CNN model and train it with train datasets.
5.	Plot the loss for both training data and validation data.
6.	Plot the image and predicted label.
### Output
![](![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q3_output.png?raw=true)?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q3/Loss.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q3/Acc.png?raw=true)
## Predict the First 2 images
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q3/pred.png?raw=true)

## Question 4

### Code
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q4/Code.png?raw=true)

### Brief Explanation
1.	Load Train and Test tsv files. 
2.	Preprocess data by cleaning phrases and saving them into clean reviews 
3.	Separate the Train and Validation Dataset. 
4.	Build a CNN model and train it.  
5.	Plot the history.  

### Output
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q4/Output.png?raw=true)

## Question 5

### Code

![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q5/Code1.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q5/Code2.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q5/Code3.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q5/Code4.png?raw=true)

### Brief Explanation
1.	Load data and keeping only the necessary columns. 
2.	Convert sentiment into Sequences. 
3.	Split the datasets to train set and test set. 
4.	Build the LSTM model and train it with training data set. 
5.	Plot the loss and accuracy for both training data and validation data. 
6.	Predict the label of first data in test set. 

### Output
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q5/Model.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q5/Output1.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q5/Output2.png?raw=true)

## Question 6

###  LSTM gave a better performance when compared to CNN, Accuracy for CNN maxed out at 59% and Accuracy for LSTM was 69% which is better than CNN. So, LSTM is better for text classification.

### Output
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q6/cnnLSTM.png?raw=true)

## Question 7

### Code
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q7/Code1.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q7/Code2.png?raw=true)

### Brief Explanation
1.	Read the data from nlp_input.txt and then close the resource.
2.	Tokenize the words in nlp_input.txt.
3.	Lemmatize all word tokens.
4.	Find trigrams and save them to a list.
5.	Count the frequency of trigrams and extract the top 10 repeated trigrams based on the frequency.
6.	Remove the frequency and save the top 10 trigrams to a list.
7.	Concatenate the sentence with the top 10 trigrams.
8.	Print the result.

### Output
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q7/Autoencoder.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q7/AfterEncoding.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q7/Acc.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q7/Loss.png?raw=true)

# Conclusion
We found how to implement classification on Images and Text. We learned to use Deep Learning Models to do our work and how to define the hyperparameters for these models. We also found out the effect of these hyperparameters on the accuracy of the model.

## [Youtube Link](https://www.youtube.com/playlist?list=PLyhkeXR3rzFIdYqDW8ORxs_6YhtyOqJ5J)