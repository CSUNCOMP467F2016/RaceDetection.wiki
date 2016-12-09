Welcome to the RaceDetection wiki!

# Important info from paper Naive-Deep Face Recognition: Touching the Limit of LFW Benchmark or Not 

LFW stands for Labeled Face in the Wild (Test for image recognition)
Deep learning tools see massive improvements over other methods
Important results: data distribution and data size do influence the recognition performance. performance gain by many existing sophisticated methods decreases as total data size increases. 
Saw a 99.5% accuracy rating on the LFW which is better than most humans, but only achieved 66% in another live test CHID for a security application
Long tail effect: The platforms database of faces is gathered from the web and therefore has an uneven distribution. Best performance was found when models have roughly 10,000 samples
As data increases additional images have less impact.

# Algorithm
Uses the Face Plus Plus Cloud Platform, which is a facial recognition tool that provides face detection and analysis.
Platform is built upon a CNN (Convolutional Neural Network) of images  
CNN- Neural Network that uses multiple layers (10) to look at different overlapping areas of the image to create a better representation of the image.  
* The process can be summarized like this:
The network is comprised of one or more (10 in our case) convolutional layers, then there is one or more (1 in our case) fully connected layer. For more details on CNN's please visit http://ufldl.stanford.edu/tutorial/supervised/ConvolutionalNeuralNetwork/

Using this platform it is possible to create a model for either an individual or group that will allow for identification in future cases. 
 
Race detection works by creating general models for the desired races and then comparing it with the test sample. The algorithm then returns the model type with the highest confidence level.
Important features for model matching are:  Centralized eyebrow, nose tip, eye center, and mouth


