# detect_wmh


## dataloader:
performs two operations:
1. preprocessing
2. split the data into training and validation set 


### cross_validation - preparing_dataset.py

In this case, two clinical data sets are treated as training data and the other one as test data.


> **def preprocess_ge3t(self, flair_path, t1_path):**

> flair_path = file location of FLAIR image of the subject 

> t1_path = file location of T1image of subject

> * Preprocess the input images of "GE3T" dataset
> * Preprocess both the FLAIR and T1 images of each subject are preprocessed
> * Create a single 3D volumetric data of each subject with 2 channels (FLAIR + T1)
> * Crop or pad the image to uniform size of 200 x 200 along "X" and "Y" dimensions
> * Normalize the image based on the following steps: gaussian normalization and morphological filling operations based on a specific threshold value
***

> **def preprocess_seg_ge3t(self, seg_path):**

> seg_path = file location of the manually annotated ground truth of the subject

> * Preprocess the ground truth images of "GE3T" dataset
> * Crop or pad the image to uniform size of 200 x 200 along "X" and "Y" dimensions
***


> **def utrecht_singapore_preprocessing_t1(self, input_image):**

> input_image = file location of the T1 image of the subject

> * Preprocess the T1 image of "Utrecht" and "Singapore" data set
> * Crop or pad the image to uniform size of 200 x 200 along "X" and "Y" dimensions
> * Normalize the image based on the following steps: gaussian normalization and morphological filling operations based on a specific threshold value
***
 

> **def utrecht_singapore_preprocessing_flair(self, input_image):**

> input_image = file location of the FLAIR image of the subject

> * Preprocess the FLAIR image of "Utrecht" and "Singapore" data set
> * Crop or pad the image to uniform size of 200 x 200 along "X" and "Y" dimensions
> * Normalize the image based on the following steps: gaussian normalization and morphological filling operations based on a specific threshold value
***


>  **def utrecht_singapore_out_preprocessing(self, input_image):**

> input_image = file location of the manually annotated ground truth of the subject

> * Preprocess the ground truth images of "Utrecht" and "Singapore" data set
> * Crop or pad the image to uniform size of 200 x 200 along "X" and "Y" dimensions
***


> **def getAxialSlices(self, input_img, output_img):**

> * Extract 2D slices along "Z" dimension of input and ground truth images
> * Return a list of corresponding (x,y) pair where x & y being a slice of input and ground truth images respectively in tensor format.
***


> **def create_dataset(self, directory, test_clinic_data):**

> directory = home directory containing all the clinical data set
> test_clinic_data = name of test data set 

> * This method is invoked from main()
> * Call preprocessing functions for training data set
> * Return the 2D axial slices of training data set and file locations of test images
***

### held_out - preparing_dataset.py

In this case, a specified number of images are treated as training set while remaining are test set.
***


> **def preprocess_ge3t(self, flair_path, t1_path):**

> flair_path = file location of FLAIR image of the subject 

> t1_path = file location of T1image of subject

> * Preprocess the input images of "GE3T" dataset
> * Preprocess both the FLAIR and T1 images of each subject are preprocessed
> * Create a single 3D volumetric data of each subject with 2 channels (FLAIR + T1)
> * Crop or pad the image to uniform size of 200 x 200 along "X" and "Y" dimensions
> * Normalize the image based on the following steps: gaussian normalization and morphological filling operations based on a specific threshold value
***

> **def preprocess_seg_ge3t(self, seg_path):**

> seg_path = file location of the manually annotated ground truth of the subject

> * Preprocess the ground truth images of "GE3T" dataset
> * Crop or pad the image to uniform size of 200 x 200 along "X" and "Y" dimensions
***


> **def utrecht_singapore_preprocessing_t1(self, input_image):**

> input_image = file location of the T1 image of the subject

> * Preprocess the T1 image of "Utrecht" and "Singapore" data set
> * Crop or pad the image to uniform size of 200 x 200 along "X" and "Y" dimensions
> * Normalize the image based on the following steps: gaussian normalization and morphological filling operations based on a specific threshold value
***
 

> **def utrecht_singapore_preprocessing_flair(self, input_image):**

> input_image = file location of the FLAIR image of the subject

> * Preprocess the FLAIR image of "Utrecht" and "Singapore" data set
> * Crop or pad the image to uniform size of 200 x 200 along "X" and "Y" dimensions
> * Normalize the image based on the following steps: gaussian normalization and morphological filling operations based on a specific threshold value
***


>  **def utrecht_singapore_out_preprocessing(self, input_image):**

> input_image = file location of the manually annotated ground truth of the subject

> * Preprocess the ground truth images of "Utrecht" and "Singapore" data set
> * Crop or pad the image to uniform size of 200 x 200 along "X" and "Y" dimensions
***


> **def getAxialSlices(self, input_img, output_img):**

> * Extract 2D slices along "Z" dimension of input and ground truth images
> * Return a list of corresponding (x,y) pair where x & y being a slice of input and ground truth images respectively in tensor format.
***


> **def create_dataset(self, directory, num_training_images):**

> directory = home directory containing all the clinical data set
> num_training_images = number of images to be trained on

> * This method is invoked from main()
> * Select random images from each clinic data set (equal to num_training_images) 
> * Call preprocessing functions for training data set
> * Return the 2D axial slices of training data set and file locations of test images
***

### dataloader.py

> **def trainTestSplit(self, dataset,val_share):**

> dataset = preprocessed data set

> val_share = validation ratio

> * Compute the length of the preprocessed data set
> * Split the datasets into train and validation sets based on validation ratio

***

> **def create_train_val_dset(self, preprocessed_data):**

> preprocessed_data = preprocessed data set from "preparing_dataset.py"

> * Return dataloader for training and validation data returned from "trainTestSplit()" in torch data type
> * The batch size and validation data set size is set in this method

***

> **def create_test_dset(self, test_data):**

> * Return dataloader for test data in torch data type
> * The batch size for test set is set in this method

***

## evaluation:

Performs two operations:
1. Generate segmentation output based on the trained model (generate y^)
2. Evaluate metrics such as dice similarity coefficient (DSC), average volume difference (AVD), Hausdorff distance, recall and f1 based on the given ground truth and predicted output images
***

### metric_results.py

Evaluate metrics - DSC, AVD, Recall, and F1
***

> **def getImages(testFilename, c):**

> testFilename = file location of ground truth image

> resultFilename = file location of the predicted output image

> * Create a binary mask for ground truth and predicate image

***

> **def getDSC(testImage, resultImage):**

> testImage = ground truth in SimpleITK format processed from getImages()

> resultImage = predicate image in SimpleITK format processed from getImages()

> * Calculate the DSC between two images

***

> **def getHausdorff(testImage, resultImage):**

> testImage = ground truth in SimpleITK format processed from getImages()

> resultImage = predicate image in SimpleITK format processed from getImages()

> * Calculate the Hausdorff distance between two images

***

> **def getLesionDetection(testImage, resultImage):**

> testImage = ground truth in SimpleITK format processed from getImages()

> resultImage = predicate image in SimpleITK format processed from getImages()

> * Calculate the Recall and F1 between two images

***

> **def getAVD(testImage, resultImage):**

> testImage = ground truth in SimpleITK format processed from getImages()

> resultImage = predicate image in SimpleITK format processed from getImages()

> * Calculate the AVD between two images

***

### test.py

Generate the predicated output based on the trained network 

***

> **def test_evaluation(self, test_subjects, checkpoint):**

> test_subjects = list of file locations of test subjects

> checkpoint = file location of trained weights to generate the segmentation output for a given test image

> * Preprocess the test subject as done in dataloader
> * Loads the model from "checkpoint" and predicts an output for the test subject
> * Calculate metric values for predicted output and saves to file "evaluation_heldout.txt"

***

## executor

train and validate the input images on the U-Net model

### train_data - train.py

> **def save_checkpoint(self, state, count, filename='checkpoints\\checkpoint.pth.tar'):**

> state = model weights

> count = current epoch

> filename = file location to save the checkpoint for each epoch

> * saves the training checkpoint for each epoch

***

> **def train_stage(self, train_loader, model, epoch, num_epochs):**

> train_loader = torch dataloader of preprocessed training images

> model = instance of U-Net model

> epoch = current epoch index

> num_epochs = total number of epochs

> * Train the preprocessed input images
> * Optimizer = Adam; learning rate = 0.0002, loss function = Dice similarity coefficient
> * Returns the average training loss of each epoch
***

> **def validation(self, val_loader, epoch_index):**

> val_loader= torch dataloader of preprocessed validation images

> epoch_index = current epoch index

> * Validates the preprocessed images based on checkpoint trained from the current epoch
> * Returns the average validation loss of each epoch
***

> **def train_data(self, preprocessed_data):**

> preprocessed data = preprocessed input images from "preparing_dataset.py"

> * Splits the data into training and validation
> * Call train_stage() with training set and validation() with validation set for a specific number of epochs
> * Call save_checkpoint() to save the trained model for each epoch
> * Save the training and validation loss in "plot_loss.txt"

***

### loss.py

> **def dice_coef_for_training(self, y_pred, y_true):**

> y_pred = predicted output

> y_true = actual ground truth

> * Return the Dice similarity score

***
> **dice_coef_loss(self, y_pred, y_true):**

> y_pred = predicted output

> y_true = actual ground truth

> * Return the Dice loss
***

## model
### unet_model.py

* defines the U-Net model as per the following figure

## utils
### plot_losses.py

> **def plot(self, csvFilename):**

> csvFilename = location of plot_loss.txt file containing the training and validation loss

> * Plot graph of training and validation loss

## main.py

* Prompts the user to execute a test case, "1" for "Held-out" & "2" for "Cross-validation" 
* Based on the scenario selected, data set is preprocessed, training and evaluated
* Checkpoint of training are saved in directory "checkpoints" and evaluation metrics are saved in "evaluation_heldout.txt"

> **def held_out_dataset(file_location,num_images):**

> file_location = home directory 

> num_images = number of images in the training set

> * data set is preprocessed, training and evaluated
***

> **def cross_validation(file_location, test_clinic_data):**

> file_location = home directory 

> test_clinic_data = clinic data as test set

> * data set is preprocessed, training and evaluated
***

