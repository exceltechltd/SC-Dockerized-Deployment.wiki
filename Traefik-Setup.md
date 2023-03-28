## Set up Traefik Proxy with HTTPS

**Reference:** [Docker Swarm Rocks](https://dockerswarm.rocks/traefik/) for Docker, Docker Swarm, Traefik & Portainer

## Intro

So, you have set up a **Docker Swarm mode** cluster.

Now you shall add a main [Traefik](https://traefik.io/) load balancer/proxy to:Now you shall add a main [Traefik](https://traefik.io/) load balancer/proxy to:

* Handle **connections**.
* **Expose** specific services and applications based on their domain names.
* Handle **multiple** domains (if you need to). Similar to "virtual hosts".
* Handle **HTTPS**.
* Acquire (generate) **HTTPS certificates automatically** (including renewals) with [Let's Encrypt](https://letsencrypt.org/).
* Add HTTP **Basic Auth** for any service that you need to protect and doesn't have its own security, etc.
* Get all its configurations automatically from **Docker labels** set in your stacks (you don't need to update configuration files).Handle connections.

Expose specific services and applications based on their domain names.
Handle multiple domains (if you need to). Similar to "virtual hosts".
Handle HTTPS.
Acquire (generate) HTTPS certificates automatically (including renewals) with [Let's Encrypt](https://letsencrypt.org/).
Add HTTP Basic Auth for any service that you need to protect and doesn't have its own security, etc.
Get all its configurations automatically from Docker labels set in your stacks (you don't need to update configuration files).

## **Starting the docker Traefik installation**


* `docker network create --driver=overlay traefik-public`
* `export NODE_ID=$(docker info -f '{{.Swarm.NodeID}}')`
* `docker node update --label-add traefik-public.traefik-public-certificates=true $NODE_ID`
* `// add your mail`
* `export EMAIL=admin@example.com`
* `// add your domain`
* `export DOMAIN=traefik.example.com`
* `export USERNAME=Admin`
* `//AVOID all sorts of characters [~!@#$%, etc.] as a pass`
* `export PASSWORD=Admin3213`
* `export HASHED_PASSWORD=$(openssl passwd -apr1 $PASSWORD)`
* `//Deploy the stack`
* `curl -L dockerswarm.rocks/traefik-host.yml -o traefik-host.yml`
* `docker stack deploy -c traefik-host.yml traefik`
* `docker stack ps traefik`


[Next](https://github.com/exceltechltd/SC-Dockerized-Deployment/wiki/Portainer-Setup)