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
  "AllowedHosts": "*",

  "SmartCareSettings": {
    "SCApiBaseUri": "`{Replace with your API URL}`/sc-api/",
    "DrugSetting": "1",
    "InvestigationSettings": "3"
  },

  //GET Days varriable
  "HTSMonth": {
    //HTS Last Tested Date in days
    "LastTestedDateInMonth": 90,
    //Get Peducatric Age in days
    "PediaticAgeByDay": 5840
  },

  "ProjectSetup": {
    "SpecialTag": "Training Portal"
  }
}

```

## Configure Properties

* `cd Properties`
* `nano launchSettings.json`
* Change ssl port `"sslPort":0`
* Change environment `"ASPNETCORE_ENVIRONMENT": "Production"`
* Save and Exit

## Create Docker file for WEB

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
COPY ["Web/Web.csproj", "Web/"]
COPY ["Domain/Domain.csproj", "Domain/"]
COPY ["Utilities/Utilities.csproj", "Utilities/"]
COPY ["Infrastructure/Infrastructure.csproj", "Infrastructure/"]
RUN dotnet restore "Web/Web.csproj"
COPY . .
WORKDIR "/src/Web"
RUN dotnet build "Web.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "Web.csproj" -c Release -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "Web.dll"]

```

* Save & Exit

## Create Dockerignore file for WEB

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

## Now Create Docker Image for WEB

* `docker build -t {Dockerhub Username}/carepro-web:v0.0.1 --file .\Web\Dockerfile .`

[Next](https://github.com/exceltechltd/SC-Dockerized-Deployment/wiki/Configure-Project-Admin)