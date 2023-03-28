## Portainer web user interface for your Docker Swarm cluster

**Reference.**: [Docker Swarm Rocks](https://dockerswarm.rocks/portainer/) for *Docker*, *Docker Swarm*, *Traefik* & *Portainer*Ref.: [Docker Swarm Rocks](https://dockerswarm.rocks/portainer/) for Docker, Docker Swarm, Traefik & Portainer

**Note**:

* All the commands shall be executed as sudo user
* All the commands shall be executed on the root directory

[Portainer](https://github.com/portainer/portainer) is a web UI (user interface) that allows you to see the state of your Docker services in a Docker Swarm mode cluster and manage it.

Follow this guide to integrate it in your [Docker Swarm](https://gitlab.com/sahaaninda/etl-custom-app/-/wikis/Docker-Swarm-Setup) mode cluster which you already deployed with a global Traefik HTTPS proxy.

Here's one of the Portainer screens:Note:

All the commands shall be executed as sudo user
All the commands shall be executed on the root directory

[Portainer](https://github.com/portainer/portainer) is a web UI (user interface) that allows you to see the state of your Docker services in a Docker Swarm mode cluster and manage it.
Follow this guide to integrate it in your [Docker Swarm](https://gitlab.com/sahaaninda/etl-custom-app/-/wikis/Docker-Swarm-Setup) mode cluster which you already deployed with a global Traefik HTTPS proxy.


## **Starting the docker Portainer installation**

* `//Your Domain`
* `export DOMAIN=portainer.example.com`
* `export NODE_ID=$(docker info -f '{{.Swarm.NodeID}}')`
* `docker node update --label-add portainer.portainer-data=true $NODE_ID`
* `//Create the Docker Compose file`
* `curl -L dockerswarm.rocks/portainer.yml -o portainer.yml`
* `//Deploy the stack`
* `// to update/install the portainer to the community edition, edit the yaml and change portainer image tag to portainer/portainer-ce and deploy the stack.`
* `docker stack deploy -c portainer.yml portainer`
* `docker stack ps portainer`

**Now Brows Your Portainer Web UI using your domain which is we already declared in top `{portainer.example.com}`**
## Here we go,
* Login to your Portainer with your username & password 
* Now You can see the Portainer screens like that 

![image](https://user-images.githubusercontent.com/92359442/159457549-0a5b67d5-81ee-4661-8294-e689f89d57ca.png)


[Next](https://github.com/exceltechltd/SC-Dockerized-Deployment/wiki/Configure-Project-API)