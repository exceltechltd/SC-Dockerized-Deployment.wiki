**To publish our application image into docker hub we need to [create and account](https://hub.docker.com/) in Docker Hub**

* **Now Create two repository for our `TUSO-API` & `TUSO-WEB` docker image which we build previously** 

![image](https://user-images.githubusercontent.com/92359442/159673085-93f95ce7-e92e-4a18-9d78-0bc303a1b36a.png)

* Create Repository for API Repository name is `sc-api`
* Create Repository for WEB Repository name is `sc-web`

## Now we are ready to published our docker image into docker hub

* **Run the following command in `Command Prompt`**
* Before published check our docker images which we already build 
* To check docker images Open `Command Prompt` and run `docker images`
* Now you can see something like that in your terminal 

![image](https://user-images.githubusercontent.com/92359442/221344147-c8a1040f-0057-433b-a0e3-07d0917e7d42.png)


## Yeah It's time to published our docker image 

* Run the following Command to push docker images into your docker hub repository 

## Before push our docker image we need to know what we actually doing

* `docker push` -> this command push our images into docker hub
* `{username}` -> after that we need to define username of our docker hub which is for me `excelazmin` then `/` 
* `sc-api` -> this is our image name
* `v0.0.1` -> this is the version of our docker image


**Now Push Our Images into Docker Hub**


* `docker push {username}/sc-api:v0.0.1`
* `docker push {username}/sc-web:v0.0.1` 


[Next](https://github.com/excel-azmin/Smart-Care-Plus-Ubuntu-Deployment/wiki/Deploy-WEB,-API-&-Database-to-Server)
