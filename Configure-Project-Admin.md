## Let's get started

**Clone Repository**

* `git clone https://github.com/labibmahir/SC_Plus_Version_2.git`

## Configure the `appsettings.json` file for Admin

```
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },

  "ConnectionStrings": {
    "DBLocation": "Data Source={Your Server IP};Initial Catalog={Your DB Name};User Id={Your DB User};Password={Your DB Password}"
  },

  "ProjectSetup": {
    "SpecialTag": "Care Pro"
  },

  "AllowedHosts": "*",

  "Session": {
    "TimeoutInSeconds": 3600
  }
}

```

## Configure Properties

* `cd Properties`
* `nano launchSettings.json`
* Change ssl port `"sslPort":0`
* Change environment `"ASPNETCORE_ENVIRONMENT": "Production"`
* Save and Exit


## Create Docker file for Admin

**Make sure to name your file like this: `Dockerfile`**

* `touch Dockerfile`
* `nano Dockerfile`
* Paste the following Code: 

```
#See https://aka.ms/containerfastmode to understand how Visual Studio uses this Dockerfile to build your images for faster debugging.

FROM mcr.microsoft.com/dotnet/aspnet:6.0 AS base
WORKDIR /app
EXPOSE 80

FROM mcr.microsoft.com/dotnet/sdk:6.0 AS build
WORKDIR /src
COPY ["SC.Web.Admin/SC.Web.Admin.csproj", "SC.Web.Admin/"]
COPY ["Domain/Domain.csproj", "Domain/"]
COPY ["Utilities/Utilities.csproj", "Utilities/"]
COPY ["Infrastructure/Infrastructure.csproj", "Infrastructure/"]
RUN dotnet restore "SC.Web.Admin/SC.Web.Admin.csproj"
COPY . .
WORKDIR "/src/SC.Web.Admin"
RUN dotnet build "SC.Web.Admin.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "SC.Web.Admin.csproj" -c Release -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "SC.Web.Admin.dll"]
```

* Save & Exit

## Create Dockerignore file for Admin

**Make sure to file name should be like this `.dockerignore`**

* `touch .dockerignore`
* `nano .dockerignore`
* Paste the following Code:

```
**/.classpath
**/.dockerignore
**/.env
**/.git
**/.gitignore
**/.project
**/.settings
**/.toolstarget
**/.vs
**/.vscode
**/*.*proj.user
**/*.dbmdl
**/*.jfm
**/azds.yaml
**/bin
**/charts
**/docker-compose*
**/Dockerfile*
**/node_modules
**/npm-debug.log
**/obj
**/secrets.dev.yaml
**/values.dev.yaml
LICENSE
README.md
```

* Save & Exit

## Now Create Docker Image for Admin

* `docker build -t {Dockerhub Username}/carepro-admin:v0.0.1 --file .\SC.Web.Admin\Dockerfile .`

[Next](https://github.com/exceltechltd/SC-Dockerized-Deployment/wiki/Publish-App-into-Docker-Hub)