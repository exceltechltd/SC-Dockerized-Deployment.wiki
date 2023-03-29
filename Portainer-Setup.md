[Portainer](https://dockerswarm.rocks/portainer/) is a web UI (user interface) that allows you to see the state of your Docker services in a Docker Swarm mode cluster and manage it.

**Note**:

* All the commands shall be executed as sudo user
* All the commands shall be executed on the root directory

## **Starting the Portainer installation**

* `export DOMAIN=portainer.example.com` - use the URL that you already setup in `A` record for portainer
* `export NODE_ID=$(docker info -f '{{.Swarm.NodeID}}')`
* `docker node update --label-add portainer.portainer-data=true $NODE_ID`

**Create the Docker Compose file**
* `curl -L dockerswarm.rocks/portainer.yml -o portainer.yml`

**Deploy the stack**
* `docker stack deploy -c portainer.yml portainer`
* `docker stack ps portainer`

**Now browse your Portainer Web UI using your domain which you already declared `{portainer.example.com}`**

* Login to your Portainer `{portainer.example.com}` with your username & password 
* After logging in, you shall see something like following



![image](https://user-images.githubusercontent.com/92359442/159457549-0a5b67d5-81ee-4661-8294-e689f89d57ca.png)


[Next](https://github.com/exceltechltd/SC-Dockerized-Deployment/wiki/Configure-Project-API)