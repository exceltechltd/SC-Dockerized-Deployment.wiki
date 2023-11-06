## Deploy all of our docker images with SQLServer DB

* **Login to your portainer**

![image](https://user-images.githubusercontent.com/92359442/159841606-ce84da27-79e3-4c79-972f-ad0828ddb6c9.png)

* **Click Primary** 
* **Create new Stack**
* `Stacks > Add Stacks > care-pro`
* Add the following YML configuration:
* Make sure to update the images with your build image name & version

```
version: '3.7' 
services: 
  sqlserverdb: 
    image: mcr.microsoft.com/mssql/server:2019-latest 
    environment: 
      - SA_PASSWORD={Your Password}
      - ACCEPT_EULA=Y 
    ports: 
      - "1433:1433"
    networks:
        - sc-network  
    volumes:
      - carepro_data:/var/opt/mssql      
  cp-api:
      image: excelazmin/carepro-api:latest

      deploy:
        restart_policy:
          condition: on-failure
        labels:
            - "traefik.docker.network=traefik-public"
            - "traefik.enable=true"
            - "traefik.constraint-label=traefik-public"
            - "traefik.http.routers.cpapi.rule=Host(`${API?Variable API not set}`)"
            - "traefik.http.routers.cpapi.entrypoints=http"
            - "traefik.http.routers.cpapi.middlewares=https-redirect"
            - "traefik.http.routers.cpapi-https.rule=Host(`${API?Variable API not set}`)"
            - "traefik.http.routers.cpapi-https.entrypoints=https"
            - "traefik.http.routers.cpapi-https.tls=true"
            - "traefik.http.routers.cpapi-https.tls.certresolver=le"
            - "traefik.http.services.cpapi.loadbalancer.server.port=80"    
      networks:
        - traefik-public
        - sc-network   
  cp-web:
      image: excelazmin/carepro-web:latest
      depends_on:
        - sc-api
      deploy:
        restart_policy:
          condition: on-failure
        labels:
            - "traefik.docker.network=traefik-public"
            - "traefik.enable=true"
            - "traefik.constraint-label=traefik-public"
            - "traefik.http.routers.cpweb.rule=Host(`${SITE?Variable SITE not set}`)"
            - "traefik.http.routers.cpweb.entrypoints=http"
            - "traefik.http.routers.cpweb.middlewares=https-redirect"
            - "traefik.http.routers.cpweb-https.rule=Host(`${SITE?Variable SITE not set}`)"
            - "traefik.http.routers.cpweb-https.entrypoints=https"
            - "traefik.http.routers.cpweb-https.tls=true"
            - "traefik.http.routers.cpweb-https.tls.certresolver=le"
            - "traefik.http.services.cpweb.loadbalancer.server.port=80"    
      networks:
        - traefik-public
        - sc-network 
  cp-admin:
      image: excelazmin/carepro-admin:latest
      deploy:
        restart_policy:
          condition: on-failure
        labels:
            - "traefik.docker.network=traefik-public"
            - "traefik.enable=true"
            - "traefik.constraint-label=traefik-public"
            - "traefik.http.routers.cpadmin.rule=Host(`${ADMIN_SITE?Variable SITE not set}`)"
            - "traefik.http.routers.cpadmin.entrypoints=http"
            - "traefik.http.routers.cpadmin.middlewares=https-redirect"
            - "traefik.http.routers.cpadmin-https.rule=Host(`${ADMIN_SITE?Variable SITE not set}`)"
            - "traefik.http.routers.cpadmin-https.entrypoints=https"
            - "traefik.http.routers.cpadmin-https.tls=true"
            - "traefik.http.routers.cpadmin-https.tls.certresolver=le"
            - "traefik.http.services.cpadmin.loadbalancer.server.port=80"    
      networks:
        - traefik-public
        - sc-network      
    
networks:
  traefik-public:
    external: true
  sc-network:
    attachable: true
volumes:
  carepro_data:      

```

## Use environment variable

![image](https://github.com/exceltechltd/SC-Dockerized-Deployment/assets/92359442/49aa0377-6a4c-44c4-a514-57419df02924)

* `API` :  `api-carepro.example.com`
* `SITE` :  `carepro.example.com`
* `ADMIN_SITE` :  `carepro-admin.example.com`
* Deploy the stack

[Next](https://github.com/exceltechltd/SC-Dockerized-Deployment/wiki/Restore-Database-on-SQLServer-DB)