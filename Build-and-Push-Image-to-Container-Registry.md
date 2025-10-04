
To get the image into the container respository, the image must be build and then pushed to the container image.

This is done by:

### Build image

In GitBash run the docker build command to build the image.
```
docker build -t prcrcontainerdeployment.azurecr.io/container-azure-deployment-api:latest ./container-azure-deployment-api
```

### Login to container registry
To login into the container registry use the following command with the password that was in Access Key in container registry.
```
docker login prcrcontainerdeployment.azurecr.io -u prcrcontainerdeployment -p <password>
```

### Push image to container registry
To push the image to container registry run this command.
```
docker push prcrcontainerdeployment.azurecr.io/container-azure-deployment-api:latest
```

### Push Image

The pushed image can now be seen in the container repository.

<img width="900" src="https://github.com/user-attachments/assets/ed9496df-1e67-43e5-85db-8670bfcf2b0e" />

