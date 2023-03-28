## Now Deploy our all docker images with SQL Server

* **Login to your portainer**

![image](https://user-images.githubusercontent.com/92359442/159841606-ce84da27-79e3-4c79-972f-ad0828ddb6c9.png)

* **Click Primary** 
* **Create new Stack**
* `Stacks > Add Stacks > smart-care`
* **Add the YML configuration from [here](https://github.com/exceltechltd/SC-Dockerized-Deployment/wiki/smart-care.yml)**
* **Use environment variable**
* `SITE` `sc.example.com`
* `API` `scapi.example.com`
* `deploy the stack`

[Next](https://github.com/exceltechltd/SC-Dockerized-Deployment/wiki/Restore-Database-on-PostgreSQL)