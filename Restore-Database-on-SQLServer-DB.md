## Upload Database into the Docker Volume

* Get the latest `CarePro` Database
* Login to your portainer
* Click Primary

![image](https://user-images.githubusercontent.com/92359442/200754629-d30cb74b-ae0a-4af8-be7d-354c1c4a7d25.png)

* Go to `Volumes`
* Search with `carepro_data` > `browse` > `data` > `Click Upload Icon`

![image](https://github.com/exceltechltd/SC-Dockerized-Deployment/assets/92359442/c4001215-a463-40a8-9907-3ce6086359e1)


## Restore Database from the Docker Volume

* Connect your `Database` with `SSMS` 

 - **Hostname:** `Your Server IP`
 - **User:** `Your DB User`
 - **Password:** `Your DB Password`

![image](https://github.com/exceltechltd/SC-Dockerized-Deployment/assets/92359442/0c00fcf5-092d-4767-aef3-e68ce0b15490)

* Restore the `CarePro.BAK` Database. 

![image](https://github.com/exceltechltd/SC-Dockerized-Deployment/assets/92359442/f6b7dc29-74f4-45e3-ae05-50ce519e5038)

[Next](https://github.com/exceltechltd/SC-Dockerized-Deployment/wiki/Browse-Your-Application)
