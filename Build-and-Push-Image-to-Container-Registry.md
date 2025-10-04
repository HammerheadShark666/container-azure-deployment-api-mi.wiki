
To get the image into the container respository, the image must be build and then pushed to the container image.

This is done by:

### Build image

In GitBash run the docker build command to build the image.
```
docker build -t prcrcontainerdeployement.azurecr.io/container-azure-deployment-api:latest ./container-azure-deployment-api
```

### Login to container registry
To login into the container registry use the following command with the password that was in Access Key in container registry.
```
docker login prcrcontainerdeployement.azurecr.io -u prcrcontainerdeployement -p <password>
```

### Push image to container registry
To push the image to container registry run this command.
```
docker push prcrcontainerdeployement.azurecr.io/container-azure-deployment-api:latest
```

### Push Image

The pushed image can now be seen in the container repository.

<img width="900" src="https://github.com/user-attachments/assets/81bbbef8-f934-48ca-b78a-a4c5aa9192f9" />


