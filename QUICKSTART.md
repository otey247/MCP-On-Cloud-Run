# Quick Start Guide

This is a condensed version of the workshop for quick reference.

## Prerequisites

- Google Cloud account with billing enabled
- Access to Google Cloud Shell

## Quick Deployment Steps

```bash
# 1. Set your project
gcloud config set project [YOUR_PROJECT_ID]

# 2. Enable required APIs
gcloud services enable \
    run.googleapis.com \
    artifactregistry.googleapis.com \
    cloudbuild.googleapis.com

# 3. Clone this repository
git clone [YOUR_REPO_URL]
cd mcp-cloudrun-workshop

# 4. Create service account
gcloud iam service-accounts create mcp-server-sa \
    --display-name="MCP Server Service Account"

# 5. Deploy to Cloud Run
gcloud run deploy zoo-mcp-server \
    --service-account=mcp-server-sa@$GOOGLE_CLOUD_PROJECT.iam.gserviceaccount.com \
    --no-allow-unauthenticated \
    --region=europe-west1 \
    --source=. \
    --labels=dev-tutorial=codelab-mcp

# 6. Grant permissions to your user
gcloud projects add-iam-policy-binding $GOOGLE_CLOUD_PROJECT \
    --member=user:$(gcloud config get-value account) \
    --role='roles/run.invoker'

# 7. Set up Gemini CLI
export PROJECT_NUMBER=$(gcloud projects describe $GOOGLE_CLOUD_PROJECT --format="value(projectNumber)")
export ID_TOKEN=$(gcloud auth print-identity-token)
mkdir -p ~/.gemini

# 8. Create Gemini settings file at ~/.gemini/settings.json
# See README.md section 8 for the settings file content

# 9. Start Gemini CLI
gemini

# 10. Test with
/mcp
Where can I find penguins?
```

## File Structure

```
mcp-cloudrun-workshop/
├── README.md          # Complete workshop documentation
├── QUICKSTART.md      # This file
├── server.py          # MCP server implementation
├── Dockerfile         # Container configuration
├── pyproject.toml     # Python dependencies
├── .gitignore         # Git ignore patterns
└── LICENSE            # Apache 2.0 License
```

## Common Commands

View logs:
```bash
gcloud run services logs read zoo-mcp-server --region europe-west1 --limit=5
```

Redeploy after changes:
```bash
gcloud run deploy zoo-mcp-server \
    --region=europe-west1 \
    --source=. \
    --labels=dev-tutorial=codelab-mcp
```

Refresh ID token:
```bash
export ID_TOKEN=$(gcloud auth print-identity-token)
```

## Troubleshooting

If you see authentication errors, refresh your ID token:
```bash
export ID_TOKEN=$(gcloud auth print-identity-token)
```

For detailed troubleshooting, see the main README.md file.
