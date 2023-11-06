We'll have to add `A` record for domain name resolution.
In your Domain's Zone Editor, add 'A' record with your public IP `{example: 142.250.205.238}` for the following subdomains

* `docker.example.com` - hostname to be used with portainer
* `portainer.example.com` - to manage the containers
* `traefik.example.com` - reverse proxy
* `carepro.example.com` - application Web access URL
* `api-carepro.example.com` - application API URL
* `carepro-admin.example.com` - application Admin access URL

[Next](https://github.com/exceltechltd/SC-Dockerized-Deployment/wiki/Docker-Swarm-Setup)