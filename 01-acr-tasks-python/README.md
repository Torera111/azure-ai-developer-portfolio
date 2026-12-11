# Azure Container Registry Tasks with Python

This project demonstrates how to create an Azure Container Registry (ACR) and build a container image with Azure Container Registry Tasks. The container hosts a small Flask inference API.

## Project structure

```text
01-acr-tasks-python/
|-- azdeploy.py          # Creates the resource group and Azure Container Registry
|-- api/
|   |-- app.py           # Flask API
|   `-- Dockerfile       # Python container definition
|-- .env                 # Bash environment variables
`-- .env.ps1             # PowerShell environment variables
```

## API endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/` | `GET` | API name, version, and endpoint list |
| `/health` | `GET` | Container health status |
| `/predict` | `GET` | Example ML prediction response |

Example response:

```json
{
  "prediction": "sample-result",
  "confidence": 0.95,
  "model_version": "v1"
}
```

## Prerequisites

- An Azure subscription
- Azure CLI
- Python 3.11 or later
- Docker Desktop, for local builds and execution

Authenticate and verify Azure CLI access:

```powershell
az login
az account show
```

## Deploy the Azure resources

Edit the values at the top of `azdeploy.py` if you need a different resource group or Azure region:

```python
rg = "torera-rg"
location = "Canada Central"
```

Run the deployment script from the project folder:

```powershell
python .\azdeploy.py
```

The script:

1. Checks Azure CLI authentication.
2. Creates the configured resource group if it does not exist.
3. Creates a Basic SKU Azure Container Registry.
4. Derives a registry name from the signed-in Azure user's object ID.
5. Writes `RESOURCE_GROUP`, `ACR_NAME`, and `LOCATION` to `.env` and `.env.ps1`.

Load the generated variables in PowerShell:

```powershell
. .\.env.ps1
```

Or in Bash:

```bash
source .env
```

## Build the image with ACR Tasks

No local Docker build is required. Azure Container Registry Tasks uploads the build context and builds the image in Azure:

```powershell
az acr build `
  --registry $env:ACR_NAME `
  --image inference-api:v1 `
  --file api/Dockerfile `
  api
```

Verify the image:

```powershell
az acr repository list --name $env:ACR_NAME --output table
az acr repository show-tags --name $env:ACR_NAME --repository inference-api --output table
```

## Run locally

Install Flask and start the API:

```powershell
pip install flask
python .\api\app.py
```

The API is available at `http://localhost:5000`.

You can also build and run it with Docker:

```powershell
docker build -t inference-api:v1 .\api
docker run --rm -p 5000:5000 inference-api:v1
```

Test the endpoints:

```powershell
Invoke-RestMethod http://localhost:5000/
Invoke-RestMethod http://localhost:5000/health
Invoke-RestMethod http://localhost:5000/predict
```

Using Bash or curl:

```bash
curl http://localhost:5000/
curl http://localhost:5000/health
curl http://localhost:5000/predict
```

## Run the image from ACR locally

Authenticate Docker with the registry:

```powershell
az acr login --name $env:ACR_NAME

docker run --rm -p 5001:5000 "$env:ACR_NAME.azurecr.io/inference-api:v1"
```

The container is available at `http://localhost:5001`.

## Clean up Azure resources

Delete the resource group and all resources created inside it:

```powershell
az group delete --name $env:RESOURCE_GROUP --yes --no-wait
```
