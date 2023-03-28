**Reference:** [Docker Swarm Rocks](https://dockerswarm.rocks/) for Docker, Docker Swarm, Traefik & Portainer

**Note:**
* All the commands shall be executed as sudo user
* All the commands shall be executed on the root directory

**About Docker Swarm Mode**:

[Docker](https://www.docker.com/) is a tool to build **containers**.

[Docker Swarm Mode](https://docs.docker.com/engine/swarm/) is great to **deploy** your application stacks to **production**, in a **distributed cluster**, using the same files used by Docker Compose locally.

So, with Docker Swarm Mode you have:

* Replicability, use the same files as when developing locally.
* Simplicity and speed for development and deployment.
* Robustness and security, with fault-tolerant clusters.

*Note*: If you have Docker installed, you already have Docker Swarm, it's integrated into Docker. You don't have to install anything else.

*Single Server*: With Docker Swarm mode you can start with a "cluster" of a single server. You can set it up, deploy your applications and do everything on single server itself. And then, when the time to grow comes, you can add more servers to the cluster. Eventually starting from a single small server, you can create your applications to be ready for massive scale.[Docker Swarm Mode](https://docs.docker.com/engine/swarm/) is great to deploy your application stacks to production, in a distributed cluster, using the same files used by Docker Compose locally.
So, with Docker Swarm Mode you have:

Replicability, use the same files as when developing locally.
Simplicity and speed for development and deployment.
Robustness and security, with fault-tolerant clusters.

Note: If you have Docker installed, you already have Docker Swarm, it's integrated into Docker. You don't have to install anything else.
Single Server: With Docker Swarm mode you can start with a "cluster" of a single server. You can set it up, deploy your applications and do everything on single server itself. And then, when the time to grow comes, you can add more servers to the cluster. Eventually starting from a single small server, you can create your applications to be ready for massive scale.

## **Install Ubuntu Server with Docker Swarm Mode**

* `//Use root user `
* `sudo su`
* `apt update && apt upgrade -y`
* `apt install openssh-server`
* `ufw allow ssh`
* `systemctl status ssh`
* `init 6`

## **Starting the docker swarm installation**


* `// add your domain`
* `export USE_HOSTNAME=docker.example.com`
* `echo $USE_HOSTNAME > /etc/hostname`
* `hostname -F /etc/hostname`
* `apt update && apt upgrade -y`
* `apt install curl`
* `curl -fsSL get.docker.com -o get-docker.sh`
* `CHANNEL=stable sh get-docker.sh`
* `rm get-docker.sh`
* `docker swarm init`
* `docker ps`
* `//Post-installation steps for Linux: Manage Docker as a non-root user`
* `sudo groupadd docker`
* `sudo usermod -aG docker $USER`
* `//Log out and log back in so that your group membership is re-evaluated.`



[Next](https://github.com/exceltechltd/SC-Dockerized-Deployment/wiki/Traefik-Setup)