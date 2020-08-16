# Steps to execute 'detect_wmh.rar'

## Directories

●	checkpoint - the checkpoint for each epoch is saved in this directory

●	configs - contains the config.json file, it allows the user to specify the required hyper-parameters for training
 
●	dataloader - to preprocess and split the data into training, validation and test data set

●	evaluation - to test the trained model and calculate the metrics for predicated image

●	executor - to train the network 

●	model - defines the network model

●	utils - contains scripts for non-deep learning operations like plotting graphs

### On executing main.py, the user is prompted to enter the file location for data set and  training case scenario:
●	1 - Held out

	Now the user is prompted to enter the number of images for training and the path to the dataset

●	2 - Cross validation

	Now the user is prompted to enter the path to the dataset and dataset to be tested




