# Main steps
The docker image is built based on what exists in the `server/` directory. First, we can ping Google's Cloud Build page to create a new docker image for us. It will then automatically be uploaded to Google Container Registry (GCR). 
1. `gcloud builds submit --tag gcr.io/<project-id>/<container-name>`
    * For us, this is `gcloud builds submit --tag gcr.io/cytybyke-c917e/cytybyke`
1. `gcloud run deploy --image gcr.io/<project-id>/<container-name>`
    * For us, this is `gcloud run deploy --image gcr.io/cytybyke-c917e/cytybyke`
    * We can skip many prompts that come up with this command by auto-populating them: `gcloud run deploy cytybyke --region us-central1 --platform managed --image gcr.io/cytybyke-c917e/cytybyke`

Back in the root directory, we update what is deployed to firebase with: `./node_modules/.bin/firebase deploy --only hosting`

After deploying, can check [logs for Cloud Run](https://console.cloud.google.com/run/detail/us-central1/cytybyke/metrics?project=cytybyke-c917e)