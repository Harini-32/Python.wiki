## Introduction:

In this ICP we learned types of types and applications of Autoencoder.

Implementation:

### Task 1:

### Add one more hidden layer to the autoencoder

First, we have created the autoencoder model, then we have add one more hidden layer with relu activation function.
Next, we compiled the autoencoder model and created the train test data.
We then compiled the model with validation data x_test and with batch size 256.

![image](https://user-images.githubusercontent.com/60243183/88444094-5e37a300-cde9-11ea-98e7-4911d44130df.png)

Output: 

![image](https://user-images.githubusercontent.com/60243183/88444124-7c050800-cde9-11ea-83c9-256f29413246.png)

### Task 2

### Prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib.

We used the autoencoder model to predict the data on the test data. then we plotted the original and the reconstructed images

![image](https://user-images.githubusercontent.com/60243183/88444237-37c63780-cdea-11ea-89b9-c11fb6e35b1c.png)

### Output:

![image](https://user-images.githubusercontent.com/60243183/88444192-e9b13400-cde9-11ea-803b-3b07051f3d7c.png)

### Task 3

### Repeat question 2 on the denoising autoencoder

Introducing Noise:

![image](https://user-images.githubusercontent.com/60243183/88444317-925f9380-cdea-11ea-8350-bae00a006cff.png)

Output:

![image](https://user-images.githubusercontent.com/60243183/88444338-aa371780-cdea-11ea-8dbb-165a974a34e6.png)

Plots of original and reconstructed images:

![image](https://user-images.githubusercontent.com/60243183/88444175-cf775600-cde9-11ea-964b-845a7741180c.png)

Output:

![image](https://user-images.githubusercontent.com/60243183/88444263-5e846e00-cdea-11ea-97df-4a7dbb4aa575.png)

### Task 4

### Plot loss and accuracy using the history object

![image](https://user-images.githubusercontent.com/60243183/88444378-d2267b00-cdea-11ea-91ba-65e3b9b9364f.png)

Output:

![image](https://user-images.githubusercontent.com/60243183/88444396-e23e5a80-cdea-11ea-9ad9-a494d2cd64e5.png)

### Bonus

### Visualize the compressed version of the input data in the middle layer

Visualization

![image](https://user-images.githubusercontent.com/60243183/88444417-fe41fc00-cdea-11ea-89d1-99c15189b05a.png)

Conclusion:

Learned types of types and applications of Autoencoder. Implemented knowledge by doing ICP.
