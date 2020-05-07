Welcome to the GoogleVisionApi-NodeJS wiki!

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




