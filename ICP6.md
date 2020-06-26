## Introduction: 

Learned clustering techniques and performed KMeans Clustering and Principal Component Analysis.

## Implementation:

Here first we have imported all the required libraries, loaded the given data set and printed value count of the Tenure column to find the number of clusters from the data set. Next, we have counted and displayed null values.

![image](https://user-images.githubusercontent.com/60243183/85821631-0e60b000-b747-11ea-9aba-d549fcd4bc6c.png)

### Output:

![image](https://user-images.githubusercontent.com/60243183/85821029-b9706a00-b745-11ea-8a63-ccf9b8abee61.png)

As we can see MINIMUL_PAYMENTS  and CREDIT_LIMIT columns have null values so we have used .mean() function to replace the null values. Now we have printed the null values again to check whether they have replaced with mean values or not. Next, he split the data into X and Y trains.

![image](https://user-images.githubusercontent.com/60243183/85821082-d2791b00-b745-11ea-80e4-0971cedcf403.png)

### Output:

![image](https://user-images.githubusercontent.com/60243183/85821132-ee7cbc80-b745-11ea-9873-8e1011c6c99c.png)

Here we have used the Elbow method to calculate the optimum number of clusters with the KMeans algorithm. 

![image](https://user-images.githubusercontent.com/60243183/85821237-2b48b380-b746-11ea-8f1a-a74175e80ff5.png)

### Output:

![image](https://user-images.githubusercontent.com/60243183/85821174-05bbaa00-b746-11ea-8a21-89b2e688c736.png)

We have applied KMeans by taking K=3 and calculated the Silhouette score. Next, we have applied standardization by scaling to the dataset.

![image](https://user-images.githubusercontent.com/60243183/85821258-3996cf80-b746-11ea-8903-e2727434db01.png)

### Output:

We can see the score has improved after standardization.

![image](https://user-images.githubusercontent.com/60243183/85821280-49161880-b746-11ea-8768-b4073fc2f01d.png)

Now we have applied PCA, this reduces the dimensions from 18 to 3. Next, we have performed  KMeans on PCA and calculated the Silhouette score. 

![image](https://user-images.githubusercontent.com/60243183/85821313-5e8b4280-b746-11ea-91f9-058e03a45dff.png)

### Output:

We have observed that score has decreased. 

![image](https://user-images.githubusercontent.com/60243183/85821384-8bd7f080-b746-11ea-8d1e-788a5d74eb4f.png)

## Conclusion:

Learned about clustering techniques, implemented knowledge by doing ICP.