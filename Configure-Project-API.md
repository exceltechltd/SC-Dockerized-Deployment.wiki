We are already completed all of server configuration to deploy our project into production server. So, our server part is okay. Now, we will configure our project.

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

**Create a Json File for Production**

* `touch appsettings.Production.json`
* `nano appsettings.Production.json`
* past the following code then save and exit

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

**Make sure to file name should be like this `Dockerfile`**

* `touch Dockerfile`
* `nano Dockerfile`
* Past the following Coder from [here](https://github.com/exceltechltd/SC-Dockerized-Deployment/wiki/Dockerfile-For-API)
* Save & Exit

## Create Dockerignore file for API

**Make sure to file name should be like this `.dockerignore`**

* `touch .dockerignore`
* `nano .dockerignore`
* Past the following Coder from [here](https://github.com/exceltechltd/SC-Dockerized-Deployment/wiki/Dockerignone-For-API)
* Save & Exit

## Create Docker Image For our Application

**To Create Docker Image Enter the Root Directory of our Application and Run This Command**

## Before run this we need to know what we actually doing

* `docker build` -> this command help us to create an image
* `-t` -> we can define Tag & version of our application here
* `--file` -> here we give the path of our application's Dockerfile
* 

## Now Create Docker Image for API

* `docker build -t {Dockerhub Username}/sc-api:v0.0.1 --file .\Api\Dockerfile .`

[Next](https://github.com/exceltechltd/SC-Dockerized-Deployment/wiki/Configure-Project-WEB)