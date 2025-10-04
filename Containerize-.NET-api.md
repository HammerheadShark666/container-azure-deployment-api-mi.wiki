### Make project containerized

Right click in project and in Add menu option select Container Orchestrator Support.

Select docker compose.

<img width="500" src="https://github.com/user-attachments/assets/059176ae-420a-46da-82dc-a1b2a90250ab" />

Select scaffolding options.

<img width="500" src="https://github.com/user-attachments/assets/c10e9360-c43d-48db-b25d-8dd49b2321b9" />

This adds the Dockerfile into the project and the docker compose files into the solution.

<img width="500" src="https://github.com/user-attachments/assets/a9dd6387-31b1-4e70-bffc-fe2e5947934e" />

### Change Dockerfile

```
# ----------------------------
# Base stage
# ----------------------------
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 80

# ----------------------------
# Build stage
# ----------------------------
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src
 
# Copy the project file and restore
COPY *.csproj ./
RUN dotnet restore
 
# Copy all source files
COPY . ./
 
# Build the app
RUN dotnet build -c $BUILD_CONFIGURATION -o /app/build
 
# ----------------------------
# Publish stage
# ----------------------------
FROM build AS publish
ARG BUILD_CONFIGURATION=Release
RUN dotnet publish -c $BUILD_CONFIGURATION -o /app/publish /p:UseAppHost=false
  
# ----------------------------
# Final stage
# ----------------------------
FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .

ENV ASPNETCORE_URLS=http://+:80

ENTRYPOINT ["dotnet", "container-azure-deployment-api.dll"]
```

### Build and Run 

To Build

```docker build -t container-azure-deployment-api .```
 
To Run

```docker run -p 8080:80 -e ASPNETCORE_ENVIRONMENT=Development container-azure-deployment-api```

Url to view 

```http://localhost:8080/swagger/index.html```