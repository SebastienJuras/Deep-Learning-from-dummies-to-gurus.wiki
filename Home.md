# The experiment n°1 - constant integer plus noise
We generate <nb_data> of arrays of size*size elements ( X ) where each element equals to :
  Xij = <label> + <X_noise> * random(0,<X_range>)
The output Y corresponds to the label of the input

<label> is a random integer which value is between 0 and X_range
<X_noise> is float that correspond to the disturbancies around the label

We use a CNN 1 layer : Convo + Relu + weight reduce_sum through tensor flows
We use a 70/30 ratio betwenn training and split
We use mean square error rate as a cost function
We use a score function that computes the percentage of correct prediction on test sample

We make vary the different parameters :
nb_data
batch_size
data_size	
learning_rate(lr)
data_range
data_noise

and we launch several time the program to monitor how many epoch it required to reach a stable 100% score and how well the algorythm converges.


## files
- cnn_fct.py : functions used by the algorythm
- cnn1c.py : the program itself
- cnn1-dg.ods : results
- cnn1dg.png : traing and test costs variation and some Weight variation picture

## notes
all the code of this experiments are : https://github.com/SebastienJuras/Deep-Learning-from-dummies-to-gurus/tree/experiment1/Experiment1-Integer-and-noise


initial parameters of tensorflow comes from tensorflow tutorials : https://www.tensorflow.org/versions/r0.11/tutorials/mnist/pros/index.html

## conclusion
Through this easy problem we are able to confirm that :
- a CNN of 1 layer is able to get the right prediction quite rapidly (in average less than 200 epoch)
- the performance of the algorythm depends of the initialization of the variables ( W1, bias and W2)

- the influence of the algorythms parameters is as following :
* nb_data : the less data we have the faster the prediction are good but with higher chance of not converging
* batch_size : the bigger the batsch size is the faster the predictions are good
* data_size : the smaller the data size is the faster the predictions are good
* learning_rate(lr) : the smaller the learning rate the faster the predictions are good. Too high value my the algorythm not converging. One of the most critical parameters
* data_range : the larger the range of data is the faster the predictions are good
* data_noise : the lower the noise level is the faster the predictions are good

All these conclusions are quite logical but with this example hels us to confirm their influence and will be used also as a referential for others experiments.

In the following plot, we can see the variation of the cost functions for taining and test and also the varaitation of one element of each weight variables.






