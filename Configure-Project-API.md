We have already completed readiness of our server environment and now we're ready to deploy our project into production server.
Our server part is ready and in the next steps we will configure our SC project.

## Let's get started

**Clone Repository**

* `git clone https://github.com/labibmahir/SC_Plus_Version_2.git`

**Firstly we will Configure API part of our application**

* `nano Program.cs`

**Define all of this Variable for Database Configuration**

```
var server = builder.Configuration["DB_SERVER"];
var port = builder.Configuration["DB_PORT"];
var user = builder.Configuration["DB_USER"];
var password = builder.Configuration["PASSWORD"];
var database = builder.Configuration["DATABASE_NAME"];
var ServerUrl = $"Server={server}; database={database}; port={port}; User ID={user}; Password={password}; Integrated Security=True" ;
```

**Declare Database Connection**

`builder.Services.AddDbContext<DataContext>(x => x.UseNpgsql(ServerUrl));`


Now Save and exit

## Configure Properties

* `cd Properties`
* `nano launchSettings.json`
* Change ssl port `"sslPort":0`
* Change environment `"ASPNETCORE_ENVIRONMENT": "Production"`
* Save and Exit

**Create a JSON File for Production**

* `touch appsettings.Production.json`
* `nano appsettings.Production.json`
* paste the following code, then save and exit

```
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

## Create Docker file for API

**MAKE SURE to name your file like this: `Dockerfile`**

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
COPY ["Api/Api.csproj", "Api/"]
COPY ["Infrastructure.PostgreSQL/Infrastructure.PostgreSQL.csproj", "Infrastructure.PostgreSQL/"]
COPY ["Domain/Domain.csproj", "Domain/"]
COPY ["Utilities/Utilities.csproj", "Utilities/"]
COPY ["Infrastructure/Infrastructure.csproj", "Infrastructure/"]
RUN dotnet restore "Api/Api.csproj"
COPY . .
WORKDIR "/src/Api"
RUN dotnet build "Api.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "Api.csproj" -c Release -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "Api.dll"]
```

* Save & Exit

## Create Dockerignore file for API

**MAKE SURE to name your file like this: `.dockerignore`**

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

## Create Docker Image for our Application

**To Create Docker Image Enter the Root Directory of our Application and Run the following Command**

* `docker build -t {Dockerhub Username}/sc-api:v0.0.1 --file .\Api\Dockerfile .`

**The docker build command explanation is as follows**

* `docker build` -> this command help us to create an image
* `-t` -> we can define Tag & version of our application here
* `--file` -> here we give the path of our application's Dockerfile
 


[Next](https://github.com/exceltechltd/SC-Dockerized-Deployment/wiki/Publish-App-into-Docker-Hub)