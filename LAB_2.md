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
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q1/Output.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q1/Output.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_2/Documentation/Q1/Output.png?raw=true)

## Question 2

### Code
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q2_code.png?raw=true)

### Brief Explanation
1.	Define 2 example dictionary.
2.	I took k(key), v(value) from the list of items that I get when I iterate over the concatenated dictionaries.
3.	Storing the sorted dictionary into the variable y

### Output
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q2_output.png?raw=true)

## Question 3

### Code
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q3_code_1.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q3_code_2.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q3_code_3.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q3_code_4.png?raw=true)

### Brief Explanation
1.	Returning the value to print function for person class. 
2.	Employee class inherits from person class.
3.	Passenger class inherits from person class.
4.	allocateSeatNum() function used to allocate seat number.
5.	getBoardingtime() function to display the boarding time for passenger.
6.	addEmployee() function used to add employee to the employee list of airline.
7.	addFlight() adds flight to the flight list of airline.
8.	flightInfor() displays the flight information.
9.	Ticket() Book ticket for passenger.

### Output
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q3_output.png?raw=true)

## Question 4

### Code
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q4_code.png?raw=true)

### Brief Explanation
1.	Using get() function from requests to get the response as a html.
2.	Parsing the response as html makes it easy to navigate throught response better.
3.	Using find_all function from beautifulSoup to find the HTML Tag with a class so that required information can be extracted from the page.

### Output
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q4_output.png?raw=true)

## Question 5

### Code
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q5_code_1.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q5_code_2.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q5_code_3.png?raw=true)

### Brief Explanation
1.	Load the data as a CSV file for processing.
2.	Finding the null values.
3.	Interpolate the values by doing mean.
4.	Encoding the data based on the wine name.
5.	Find the correlation of quality and features.
6.	Using Naïve Bayes, KNN & SVM

### Output
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q5_output.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q5_output_1.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q5_output_2.png?raw=true)

## Question 6

### Code
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q6_code_1.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q6_code_2.png?raw=true)

### Brief Explanation
1.	First loaded the CSV file and found the null values.
2.	Then I interpolated the null values to get fill the null values to get a better result.
3.	Visualized the data using graph.
4.	Select the most correlated columns.
5.	Use scaler so that better model can be trained.
6.	Using elbow method found that K = 2 gives the best output.

### Output
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q6_output.png?raw=true)

## Question 7

### Code
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q7_code_1.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q7_code_2.png?raw=true)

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
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q7_output.png?raw=true)

## Question 8

### Code
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q8_code_1.png?raw=true)
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q8_code_2.png?raw=true)

### Brief Explanation
1.	First loaded the CSV file and found the null values.
2.	Then I interpolated the null values to get fill the null values to get a better result.
3.	Plotted the heatmap for the correlation.
4.	Printing correlation value of ‘Species’ will all other columns.
5.	Preparing data and then creating the model and then using fit function to train the model.
6.	Evaluated the performance of the model using R^2(regression score function) and RMSE(Root Mean Square Error).
7.	Created a plot of the predicted vs original values.

### Output
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q8_output.png?raw=true)

# Conclusion
We found how to implement classification on Images and Text. We learned to use Deep Learning Models to do our work and how to define the hyperparameters for these models. We also found out the effect of these hyperparameters on the accuracy of the model.

## [Youtube Link](https://www.youtube.com/playlist?list=PLyhkeXR3rzFIdYqDW8ORxs_6YhtyOqJ5J)