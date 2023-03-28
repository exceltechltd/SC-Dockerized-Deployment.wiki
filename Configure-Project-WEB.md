## Let's get started

**Clone Repository**

* `git clone https://github.com/labibmahir/SC_Plus_Version_2.git`
* Open with VS Code if you don't have download from [here](https://code.visualstudio.com/download)


## Create Docker file for WEB

**Make sure to file name should be like this `Dockerfile`**

* `touch Dockerfile`
* `nano Dockerfile`
* Past the following Coder from [here](https://github.com/exceltechltd/SC-Dockerized-Deployment/wiki/Dockerfile-For-WEB)


## Create Dockerignore file for WEB

**Make sure to file name should be like this `.dockerignore`**

* `touch .dockerignore`
* `nano .dockerignore`
* Past the following Coder from [here](https://github.com/exceltechltd/SC-Dockerized-Deployment/wiki/Dockerignone-For-WEB)
* Save & Exit

## Now Create Docker Image for WEB

* `docker build -t {Dockerhub Username}/sc-web:v0.0.1 --file .\Web\Dockerfile .`

[Next](https://github.com/exceltechltd/SC-Dockerized-Deployment/wiki/Publish-App-into-Docker-Hub)