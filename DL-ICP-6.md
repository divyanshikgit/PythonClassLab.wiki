Below is the YouTube link for the DL ICP 6 Assignment-
https://youtu.be/w4Sw1cPutM8

## Student ID: 12574897 Student Name: Divyanshi Kothari

## 1.  Add one more hidden layer to autoencoder

Here we have created the autoencoder model. The hidden layer is added with "relu" activation and 512 neurons on the encoding side.
Then the model is combined with x_test with the number of epochs set to 5 and batch size 256.
Below is the code and output as follows

## OUTPUT

![](https://github.com/divyanshikgit/PythonClassLab/blob/main/DL%20ICP%206/Screen%20Shot/1.png)

![](https://github.com/divyanshikgit/PythonClassLab/blob/main/DL%20ICP%206/Screen%20Shot/2.png)


## 2. Do the prediction on the test data and then visualize one of the reconstructed version of that test data. Also, visualize the same test data before reconstruction using Matplotlib

Here the autoencoder model is used for prediction on the test data. Then it is plotted and the data is reconstructed.
Below is the code and output as follows

## OUTPUT

![](https://github.com/divyanshikgit/PythonClassLab/blob/main/DL%20ICP%206/Screen%20Shot/3.png)

![](https://github.com/divyanshikgit/PythonClassLab/blob/main/DL%20ICP%206/Screen%20Shot/4.png)

## 3. Repeat the question 2 on the denoisening autoencoder

Here we are introducing noise in the x_test data and fitting it to the autoencoder.
Here 10 epochs are created and the batch size is 256.
Here there is Original Image in the x_test data.
Reconstructed Image with noise in the x_test data.
Below is the code and output as follows

## OUTPUT
![](https://github.com/divyanshikgit/PythonClassLab/blob/main/DL%20ICP%206/Screen%20Shot/5.png)

![](https://github.com/divyanshikgit/PythonClassLab/blob/main/DL%20ICP%206/Screen%20Shot/6.png)

![](https://github.com/divyanshikgit/PythonClassLab/blob/main/DL%20ICP%206/Screen%20Shot/7.png)

![](https://github.com/divyanshikgit/PythonClassLab/blob/main/DL%20ICP%206/Screen%20Shot/8.png) 

## 4. Plot loss and accuracy using the history object
Here the loss and accuracy of the history is generated.
Below is the code and output as follows

## OUTPUT

![](https://github.com/divyanshikgit/PythonClassLab/blob/main/DL%20ICP%206/Screen%20Shot/9.png)

## Bonus Question: 1.Visualize the compressed version of the input data in the middle layer
Here the compressed version of the input data is generated with the middle layer.

## OUTPUT

![](https://github.com/divyanshikgit/PythonClassLab/blob/main/DL%20ICP%206/Screen%20Shot/10.png)

## Conclusion
So in this class we have learnt about different types and applications of Autoencoder.
