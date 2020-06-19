## Introduction: 

Implemented the Naïve Bayes method, SVM method using the scikit-learn library, and calculated correlation between‘survived’(target column) and the ‘sex’ column for the Titanic use a case in class.

## Implementation:

## Correlation

Here first we have imported pandas library and then calculated the correlation between the required columns using the .corr() function. The output result shows a positive correlation depicting that both the quantities are dependent on each other and change in the same direction.

![image](https://user-images.githubusercontent.com/60243183/85099629-dfd55900-b1cb-11ea-8cee-e46e2a22811f.png)

## Naïve Bayes method using scikit-learn library

* Here first we have loaded the dataset using the read method of pandas.
* Next we Split the data into Training sets and Testing sets using the train_test_split function of scikit-learn.
* Then we call the naive bayes classifier model and training it with the train sets using the fit method.
* Now we made predictions using the predict method on the model.
* Then we evaluated the model by calculating the accuracy score.

![image](https://user-images.githubusercontent.com/60243183/85099677-085d5300-b1cc-11ea-9aae-69bb4d8577ac.png)

## Output

![image](https://user-images.githubusercontent.com/60243183/85099708-21660400-b1cc-11ea-96a7-0cd2975a92d7.png)

## SVM method using the scikit-learn library

This is almost similar to the previous program but the only difference is that we import SVC instead of GaussianNB packages in the program.

![image](https://user-images.githubusercontent.com/60243183/85099774-4fe3df00-b1cc-11ea-9b80-c447c7f571b2.png)

![image](https://user-images.githubusercontent.com/60243183/85099752-4195c300-b1cc-11ea-9f3e-e4e29fa2d910.png)

## Conclusion:
On comparing the accuracy score, the naïve bayes classifier has a much higher score as compared to SVM hence in this scenario NB classifier is a better algorithm for this data set.