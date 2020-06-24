## Introduction: 

In this ICP there are two tasks 

1. Delete all the outlier data for the GarageArea field 
2. Create Multiple Regression for the “wine quality” dataset

## Implementation:

### Task 1

* Here first we read the data set with the panda's library 
* Used matplotlib to display the scatter plot for data with GarageArea on X axis and SalePrice on Y axis.
* Plotted the data before and after deleting outlier data.

![image](https://user-images.githubusercontent.com/60243183/85510531-7a1b0f80-b5c5-11ea-9a49-dc02d3f2283d.png)

![image](https://user-images.githubusercontent.com/60243183/85510570-899a5880-b5c5-11ea-9181-c7ca7d2ae522.png)

![image](https://user-images.githubusercontent.com/60243183/85510601-98810b00-b5c5-11ea-8cba-0eddd5b4ae2c.png)

### Task 2

* Here we first read the dataset using pandas.
* Next, we found the top three correlated features on which the target feature depends using the .corr() function.
* Now we have build a and train linear regression model and split the data set to train and test using the fit and train_test_split functions.
* Now we made predictions using the predict method on the model.
* Next we evaluate the model by calculating the R^2 and RMSE(Root mean square error) values.
* The value of RMSE is 0.013811674843193865 and the value of R2 should is  0.34339626754851127

![image](https://user-images.githubusercontent.com/60243183/85510714-c2d2c880-b5c5-11ea-9467-29ecc82ce4a5.png)

![image](https://user-images.githubusercontent.com/60243183/85510745-cf572100-b5c5-11ea-998a-77e9a6a787bb.png)

![image](https://user-images.githubusercontent.com/60243183/85512728-34137b00-b5c8-11ea-8c94-11b666bab5da.png)

## Conclusion:

Learned about Regression techniques.
