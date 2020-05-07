Welcome to the GoogleVisionApi-NodeJS wiki!
# Introduction :
## Purpose -
To create a web application using Node.js and Google Vision API that uploads an image from a browser client and invokes a server side program that receives the image data and sends it to the Google Cloud Vision Labeling service and takes the resulting label annotations and returns an HTML response to the browser client. 
Application name - Image Label Detector

# URL :  https://samplevision-275523.uc.r.appspot.com/

# Set up Cloud Vision API : 
To use the vision API in our GAE project, we first need to set up the project accordingly. Here is a step wise process of setting up the cloud vision api for the project : <br>
### STEP 1 - Create Credentials

Following are the steps to create credentials : <br>
1. Visit Google Cloud Developers Console <br>
2. Navigate to the project created <br>
3. From the left navigation, click API Manager > Credentials. <br>
![credentials](https://github.com/NischithaCNagaraju/GoogleVisionApi-NodeJS/blob/master/credentials.PNG)
4. Click Create credentials > API key. <br>
5. Choose the Browser key, enter a name for this key and click Create. <br>
6. Copy the key from the dialog box and keep it secure. <br>

### STEP 2 - Enabling the Cloud Vision API <br>
To enable the Cloud Vision API for the credentials just created we follow the following steps : <br>
1. From the left navigation, click API Manager > Overview, search for the "Cloud Vision API". <br>
2. Click on Cloud Vision API. <br>
3. Click Enable API. <br>
![enableapi](https://github.com/NischithaCNagaraju/GoogleVisionApi-NodeJS/blob/master/enableapi.PNG)
### STEP 3 - Updating the configuration variables in config.js file of the project <br>

# Description of Code & GitHub Repository: 

### Front end- index.js
Created a simple upload HTML form to get the file upload and send it to the server side. Used routes for sending the requests to index.js file and getting the request back from .js to .ejs file(server side). 

### Server side- index.ejs
To handle the server side we created an .js file called index.ejs. Initially we have to do 'Imports the Google Cloud client library' by calling "const vision = require('@google-cloud/vision');"

Google Cloud Platform (GCP) offers an APIs that provides access to pre-trained machine learning models with a single API call: Google Cloud Vision API. The main following we have used as part of server side code:
 * We have import the Cloud Vision API and call the API method “ImageAnnotatorClient” to instantiate a 
   client.
 * While setting up our google cloud platform in the dashboard, we download its 
   private key as a JSON file and its called "samplevisionkey.json". So this key will give privilege to 
   access private data on behalf of our account outside Google Cloud environments(i.e., in our 
   application). We need pass this to Cloud Client Libraries in server side code need, so it can generate 
   the our account credentials at runtime.
 * For to store the uploaded image to analyze, we have used "Multer" - it is node.js middleware for 
   handling multipart/form-data which is primarily used for uploading files. So in particular we have used 
   "multer.diskStorage" to set the storage and gives us full control of storing uploaded image file to 
   disk.
 * To Performs label detection on the image file the GCP offers an predefined called as ".labelDetection" 
   where in it is associated with client and takes in the uploaded file and sends the data to frontend. 
   "client.labelDetection(req.file.path)" is a line of code from our project that is used to perform label 
   detection.



# Demonstration of working Application:

1. Here, we select the file to upload.
![enableapi](https://github.com/NischithaCNagaraju/GoogleVisionApi-NodeJS/blob/master/enableapi.PNG)
2. Here, the photo we posted, will be displayed.
![enableapi](https://github.com/NischithaCNagaraju/GoogleVisionApi-NodeJS/blob/master/enableapi.PNG)
3. Labels will be displayed according to the image.
![enableapi](https://github.com/NischithaCNagaraju/GoogleVisionApi-NodeJS/blob/master/enableapi.PNG)
4. Dashboard
![enableapi](https://github.com/NischithaCNagaraju/GoogleVisionApi-NodeJS/blob/master/enableapi.PNG)


