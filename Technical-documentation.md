# detect_wmh


## dataloader:
performs two operations:
1. preprocessing
2. split the data into training and validation set 
***

### cross_validation - preparing_dataset.py

In this case, two clinical data sets are treated as training data and the other one as test data.
***


**def preprocess_ge3t(self, flair_path, t1_path):**

* Preprocess the input images of "GE3T" dataset
* Preprocess both the FLAIR and T1 images of each subject are preprocessed
* Create a single 3D volumetric data of each subject with 2 channels (FLAIR + T1)
* Crop or pad the image to uniform size of 200 x 200 along "X" and "Y" dimensions
* Normalize the image based on the following steps: gaussian normalization and morphological filling operations based on a specific threshold value
***



**def preprocess_seg_ge3t(self, seg_path):**

* Preprocess the ground truth images of "GE3T" dataset
* Crop or pad the image to uniform size of 200 x 200 along "X" and "Y" dimensions

**def utrecht_singapore_preprocessing_t1(self, input_image):**

* Preprocess the T1 image of "Utrecht" and "Singapore" data set
* Crop or pad the image to uniform size of 200 x 200 along "X" and "Y" dimensions
* Normalize the image based on the following steps: gaussian normalization and morphological filling operations based on a specific threshold value 

**def utrecht_singapore_preprocessing_flair(self, input_image):**

* Preprocess the FLAIR image of "Utrecht" and "Singapore" data set
* Crop or pad the image to uniform size of 200 x 200 along "X" and "Y" dimensions
* Normalize the image based on the following steps: gaussian normalization and morphological filling operations based on a specific threshold value

 **def utrecht_singapore_out_preprocessing(self, input_image):**

* Preprocess the ground truth images of "Utrecht" and "Singapore" data set
* Crop or pad the image to uniform size of 200 x 200 along "X" and "Y" dimensions

**def getAxialSlices(self, input_img, output_img):**


**def create_dataset(self, directory, test_clinic_data):**