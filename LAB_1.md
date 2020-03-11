# Introduction
In this lab assignment we focused on the basic of python and progressed into Machine Learning. 
The datasets used in this Assignment are:
1.	Iris Species - Classify iris plants into three species in this classic dataset, UCI Machine Learning, https://www.kaggle.com/uciml/iris
2.	Fish market - Database of common fish species for fish market, Aung Pyae, https://www.kaggle.com/aungpyaeap/fish-market
3.	Wine Quality, Raj Parmar, https://www.kaggle.com/rajyellow46/wine-quality

# Team Members
Ashish Pant (3)
Shufeng Li (20)

# Objective
Our objective is to use some concepts of Python such as Dictionary, Lists, Tuples, OOPs concept, web scrapping etc to solve some of the problems. Here are the list of Questions:
1.	Given a collection of integers that might contain duplicates, nums, return all possible subsets
2.	Concatenate two dictionaries and sort the concatenated dictionary by value.
3.	Airline Booking Reservation System
4.	Go to https://catalog.umkc.edu/course-offerings/graduate/comp-sci/ and fetch the course name and overview of course.
5.	Perform three classification algorithms Naïve Bayes, SVM and KNN on any dataset.
6.	Apply K-means on the dataset and report which K is the best using the elbow method.
7.	Write a program in which take an Input file, use the simple approach to summarize a text file, read the data, tokenize the text into words and apply lemmatization technique on each word, find all the trigrams for the words, extract the top 10 of the most repeated trigrams based on their count, find all the sentences with the most repeated trigrams, extract those sentences and concatenate and print the concatenated result.
8.	Create Multiple Regression by choosing a dataset of your choice. Evaluate the model using RMSE and R2.

# Approach/ Methodology

## Question 1

### Code
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q1_code.png?raw=true)

### Brief Explanation
1.	Created a function named subset which takes input a list of numbers and returns a set of subsets.
2.	First if the list passed is empty it will return empty list.
3.	If not empty, then sort the numbers to avoid duplicates.
4.	We created a SubsetsHelper function which helps us to find subset recursively.
5.	It check if the subset is not in the results and not a null subset
6.	Then we do a recursive call to the SubsetsHelper function to find the subset values.

### Output
![](https://github.com/akkipant/CSEE490-Python-and-Deep-Learning-Programming/blob/master/LAB_1/Documentation/Q1_output.png?raw=true)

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
We found how to implement different thing in machine learning and find insights from data. By preforming all the tasks we got a better understanding of all the concepts that are explained in the class to us.

## [Youtube Link](https://www.youtube.com/watch?v=QsLp6MMWF0A&list=PLYWbhd6AQk8E0tICz2d6R4LBBmIPGfWnU)