# Web API

## main function

### api.py

Run this file to start the web server at the localhost (http://127.0.0.1:5000/) to use the web interface

> **def allowed_file(filename):**

> This method is used to verify the file extension with respect to the values provided in the variable ALLOWED_EXTENSIONS
***

> **def home():**

> This method is to display the home page(home.html) of the application when the program is executed
***

> **def upload_file():**

This method is used to handle the get and post requests 

> * The files uploaded from the home page are saved locally in the static folder

> * In case the files are uploaded wrongly or the form is submitted without the files then the error message from the fileerror.html will be displayed

> * The main method from the test.py file is called to process the input images

> * Once the images are processed the output will be stored as predicted_output.nii in the static folder 

> * Then the input images are removed from the static folder

> * The output will be displayed in the webpage through the viewer.html
***

### test.py

The below changes has to be done in this file

> * Update the value of the variable to modify the path of test_subject, flair_path, t1_path and path(checkpoint path)
***

## Static Folder

> * checkpoint should be placed in the checkpoint folder

> * This folder contains webpage background image, loading gif file, input files, output file, papaya viewer css and javascript files
***

## Templates Folder

This folder contains all the html templates

> * cmb.html - As the CMB implementation is not yet complete, this file is used to display the appropriate message to the user

> * fileerror.html - This template is used when the incorrect file is uploaded or no files are uploaded 

> * home.html - This template is used as the home page of the application

> * viewer.html - This template is used to display the output image in the webpage 

