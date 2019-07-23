Welcome to the Python_Lab2 wiki!

1. We have taken Crimedataset where 'medv' column is the target column depends on other features in the data. In the first instant We have used SGD optimizer,learning rate = 0.1,batch size = 64 and sigmoid activation function. In the second instant We have used Adam optimizer,learning rate = 0.2,batch size = 32 and tanh activation function. The loss has increased. It may be one of the factor that learning rate has increased so that model tries to train fast and accuracy decreases. The other factors are change in activation function, batch size and optimizer.

Please find the screenshots below

![](https://raw.githubusercontent.com/gbhmh/Python_Lab2/master/Sreenshots/1_1_1.JPG)

![](https://raw.githubusercontent.com/gbhmh/Python_Lab2/master/Sreenshots/1_1_2.JPG)

![](https://raw.githubusercontent.com/gbhmh/Python_Lab2/master/Sreenshots/1_1_3.JPG)

after changing parameters

![](https://raw.githubusercontent.com/gbhmh/Python_Lab2/master/Sreenshots/1_2_1.JPG)

![](https://raw.githubusercontent.com/gbhmh/Python_Lab2/master/Sreenshots/1_2_2.JPG)



2. We have taken Heart where 'target' column is the target column depends on other features in the data. In the first instant We have used SGD optimizer,learning rate = 0.1,batch size = 256 and sigmoid activation function. In the second instant We have used Adam optimizer,learning rate = 0.2,batch size = 128 and tanh activation function. The accuracy has decreased. It may be one of the factor that learning rate has increased so that model tries to train fast and accuracy decreases. The other factors are change in activation function, batch size and optimizer.

Please find the screenshots below

![](https://raw.githubusercontent.com/gbhmh/Python_Lab2/master/Sreenshots/2_1_1.JPG)

![](https://raw.githubusercontent.com/gbhmh/Python_Lab2/master/Sreenshots/2_1_2.JPG)

![](https://raw.githubusercontent.com/gbhmh/Python_Lab2/master/Sreenshots/2_1_3.JPG)

after changing parameters

![](https://raw.githubusercontent.com/gbhmh/Python_Lab2/master/Sreenshots/2_2_1.JPG)

![](https://raw.githubusercontent.com/gbhmh/Python_Lab2/master/Sreenshots/2_2_2.JPG)


3. We have taken Spam where 'category' column is the target column depends on text feature in the data using CNN Creating Embedding layer as the input layer with 2000 feature set, input length as the max length of a sentence and 20% of dropouts.
Using relu activation function in the Convolution layer of single dimension with 128 neurons with 3 one dimension filter. Adding MaxPooling layer with 2 pool size. Added one more relu activation function Convolution layer with 128 neurons with a feature detector of 2. Adding MaxPooling layer with 2 pool size. Flattening to the single vector. Adding the output layer with sigmoid activation function as there are only 2 categories (binary Classification).
After building the model - running the model with 5 epochs, 32 batch size.
Checking the train data accuracy, score and the validation data accuracy, score

![](https://raw.githubusercontent.com/gbhmh/Python_Lab2/master/Sreenshots/3_1_1.JPG)

![](https://raw.githubusercontent.com/gbhmh/Python_Lab2/master/Sreenshots/3_1_2.JPG)

4. We have done analysis on the same dataset using LSTM model. Created a model and built with LSTM layer. Checking the train data accuracy, score and the validation data accuracy, score
 

Please find the screenshots below

![](https://raw.githubusercontent.com/gbhmh/Python_Lab2/master/Sreenshots/4_1_1.JPG)

![](https://raw.githubusercontent.com/gbhmh/Python_Lab2/master/Sreenshots/4_1_2.JPG)

5. CNN shows more better results compared to LSTM model in case of text classification with large set of data where as in case of small data set, the accuracies and the loss functions are almost same.
The accuracies are more than 98% in case of spam dataset.

6. We have taken monkey species dataset. I am unable to run it in Google collab as dataset is huge to upload to drive. Dataset contains images in the training folder and validation folder. After removing the stopwords tokenized and stemmed with Snowball-Stemmer. Both the datasets after preprocessing are stored in the dictionary. words are converted into the vectors after tokenizing.
CNN model is created and used softmax as the activation function for the last layer. optimizer: Adam() batch size: 256 epochs: 5 Model is evaluated for accuracy.

Please find the screenshots below

![](https://raw.githubusercontent.com/gbhmh/Python_Lab2/master/Sreenshots/6_1_1.PNG)

![](https://raw.githubusercontent.com/gbhmh/Python_Lab2/master/Sreenshots/6_1_2.PNG)

![](https://raw.githubusercontent.com/gbhmh/Python_Lab2/master/Sreenshots/6_1_3.PNG)

![](https://raw.githubusercontent.com/gbhmh/Python_Lab2/master/Sreenshots/6_1_4.PNG)


Thank you