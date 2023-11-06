**To publish our application image into docker hub we'll be using the docker hub account which we already created in the previous step**
 
* **Now create three repository for our `CarePro-API` , `CarePro-WEB` & `CarePro-ADMIN` docker image which we built previously** 

![image](https://user-images.githubusercontent.com/92359442/159673085-93f95ce7-e92e-4a18-9d78-0bc303a1b36a.png)

* Create API Repository as: `carepro-api`
* Create WEB Repository as: `carepro-web`
* Create ADMIN Repository as: `carepro-admin`

## Now we are ready to publish our docker images into docker hub

* **Run the following command in `Command Prompt`** on your local machine
* `docker images`
* Before publishing, re-check the docker images which we already built 
* Now you shall see something like the following in your terminal:

![image](https://github.com/exceltechltd/SC-Dockerized-Deployment/assets/92359442/f758978e-56f1-4a28-baad-4b11c873ace0)



## Now, it's time to publish our docker images 

**Run the following Command to push docker images into your docker hub repository**

* `docker push {username}/carepro-api:v0.0.1`
* `docker push {username}/carepro-web:v0.0.1` 
* `docker push {username}/carepro-admin:v0.0.1` 

## Explanation of the syntax [which we used above] to push docker images

* `docker push` -> this command push our images into docker hub
* `{username}` -> after that we need to define username of our docker hub which is for me `excelazmin` then `/` 
* `carepro-api` -> this is our image name
* `v0.0.1` -> this is the version of our docker image




[Next](https://github.com/exceltechltd/SC-Dockerized-Deployment/wiki/Deploy-WEB,-API-&-Database-to-Ubuntu-Server-using-Portainer)
