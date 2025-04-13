## Explanation of Code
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