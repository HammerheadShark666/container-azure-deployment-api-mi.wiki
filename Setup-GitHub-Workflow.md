### Setup GitHub Workflow

In Github setup the following secrets:

* AZURE_RESOURCE_GROUP - Resource group azure services are in
* AZURE_CONTAINER_REGISTRY -  Azure container registry name
* AZURE_REGISTRY_USERNAME - Azure container registry admin username
* AZURE_REGISTRY_PASSWORD Azure container registry admin password 
* AZURE_CONTAINER_APP_NAME - Container app name
* AZURE_CONTAINER_APP_NAME - Name of container in registry
* AZURE_CREDENTIALS - Credentials from creating Service Principal in Azure
 
### Create Service Principal

Run these command to create service principal and get AZURE_CREDENTIALS value.

```
az login --tenant <tenantId>
az account set --subscription <subscriptionId>
az ad sp create-for-rbac --name <name> --role contributor --scopes /subscriptions/<subscriptionId> --sdk-auth
```

### Github Workflow file

This is the Github workflow file used to build the container image and deploy it to the container registry.

```
  # Deploy
name: Deploy to Azure Container App

on:
  push:
    branches:
      - main
  workflow_dispatch: 
  
jobs:
  build-and-deploy:
    runs-on: ubuntu-latest 
    steps:
    - uses: actions/checkout@v4	
    
    - name: Setup .NET Core
      uses: actions/setup-dotnet@v4
      with:
        dotnet-version: 8.0.x		
        
    - name: Build
      run: dotnet build ./container-azure-deployment-api/container-azure-deployment-api.csproj --configuration Release 
      
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v3
      
    - name: Log in to ACR
      uses: docker/login-action@v3
      with:
        registry: ${{ secrets.AZURE_CONTAINER_REGISTRY }}.azurecr.io
        username: ${{ secrets.AZURE_REGISTRY_USERNAME }}
        password: ${{ secrets.AZURE_REGISTRY_PASSWORD }}	
        
    - name: Build and push container image to ACR
      uses: docker/build-push-action@v6
      with:
        context: container-azure-deployment-api
        push: true
        tags: ${{ secrets.AZURE_CONTAINER_REGISTRY}}.azurecr.io/${{ secrets.AZURE_CONTAINER_NAME }}:${{ github.sha }}
        file: container-azure-deployment-api/Dockerfile 
        
    - name: Azure Login
      uses: azure/login@v2
      with:
        creds: ${{ secrets.AZURE_CREDENTIALS }} 
        
    - name: Deploy and Azure Container Apps
      uses: azure/container-apps-deploy-action@v1	  
      with:
        imageToDeploy: ${{ secrets.AZURE_CONTAINER_REGISTRY }}.azurecr.io/${{ secrets.AZURE_CONTAINER_NAME }}:${{ github.sha }}
        resourceGroup: ${{ secrets.AZURE_RESOURCE_GROUP }}
        containerAppName: ${{ secrets.AZURE_CONTAINER_APP_NAME }}
        environmentVariables: |
          ASPNETCORE_ENVIRONMENT=Development


```

### Workflow Process

<img width="400" src="https://github.com/user-attachments/assets/9b36e3da-6c44-4078-9758-5c367afb8763" />

### Container Registry 

<img width="1200" src="https://github.com/user-attachments/assets/edddc2a6-3506-4c69-aa0b-1f3596fbc162" />

### Container App

<img width="1200" src="https://github.com/user-attachments/assets/edf10fa9-8058-44c2-a8cf-7c7e2ac086f4" />
