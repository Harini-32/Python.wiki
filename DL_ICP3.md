## Introduction:

In this ICP we have learned types ANNs and Recurrent Neural Network

## Implementation

## Task 1

Three mistakes in the source code.

* The input_dim given is 2000 which is missing.

* There are three values in the target column of the dataset so the output neurons should be 3

* The activation function should be Softmax instead of Sigmoid as it works better for the Multiclass classification.

![image](https://user-images.githubusercontent.com/60243183/87828666-6b81ea00-c84b-11ea-9fe5-20fdc9afbd78.png)

## Task 2

Adding the embedding layer to the model

We have added the embedding layer and observed Loss value and Accuracy value. Accuracy value decreased from 0.50 to 0.48. The loss value increased from 0.8 to 1.14.

![image](https://user-images.githubusercontent.com/60243183/87829308-ca942e80-c84c-11ea-9bf7-5dbba6646c85.png)

## Task 3

20_newsgroup data set 

We have applied the code on the News group dataset and calculated the Accuracy and Loss values.

![image](https://user-images.githubusercontent.com/60243183/87829511-38d8f100-c84d-11ea-9ee5-d40877e8b9f6.png)

![image](https://user-images.githubusercontent.com/60243183/87829600-5f972780-c84d-11ea-9671-fb383fa6cc15.png)

## Bonus

We have plotted the loss and accuracy using history object

![image](https://user-images.githubusercontent.com/60243183/87829658-79386f00-c84d-11ea-980f-6073efc6c09a.png)

![image](https://user-images.githubusercontent.com/60243183/87829702-8a817b80-c84d-11ea-8887-477a7653fa49.png)

## Conclusion: 

Learned types ANNs and Recurrent Neural Network, implemented knowledge by doing ICP
