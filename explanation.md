## Explanation of Code
### 1. upload.js
- JavaScript file that runs when a user uploads an image to the website. 
- Contains an event listener that detects when the form is submitted, and then retrieves the post data from app.js. 
- Will then generate the client-side view for the user, which displays the image and formatted list of labels processed by Google Cloud Vision
### 2. app.js
- Contains the initialization and setup code for the main project. 
- Initializes multer, which allows users to upload images, and google cloud vision, which allows us to process the image. 
- app.js contains the method detectLabels which handles on the server side image uploading and sending to google vision's client libraries, and returns the resulting labeled annotations.
### 3. index.ejs
- HTML doc that contains the websites structure.
- HTML form used to retrieve user input and button response
- div tags used alongside JavaScript to display image and list of labels to user client-side
- script tags initialized at end of document


## Google Cloud Setup and Deployment

### 1. Enable Vision API

- Go to https://console.cloud.google.com/
- Navigate to APIs & Services > Library
- Search for "Cloud Vision API" and enable it

### 2. Create Service Account for Vision API

- Go to IAM & Admin > Service Accounts
- Create a new service account:
  - Name: `vision`
  - Role: "Cloud Vision API User"
- Go to the "Keys" tab
  - Create a new key (JSON)
  - Download and save the file (e.g., `elegant-door-454117-b4-7a2e02a6e5cb.json`)

## Command Line Deployment

```bash
# 1. Initialize Google Cloud CLI
gcloud init

# 2. Export path to service account key
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/elegant-door-454117-b4-7a2e02a6e5cb.json"

# 3. Deploy to App Engine
gcloud app deploy