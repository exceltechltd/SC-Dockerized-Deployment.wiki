```
version: '3.7' 
services: 
  db: 
    image: postgres:14.1-alpine
    restart: always 
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=Excel-ASP@2023
      - POSTGRES_HOST_AUTH_METHOD=trust
    ports: 
      - "5432:5432"
    volumes:
      - sc_data:/var/lib/postgresql/data
    networks:
      - sc-network
  sc-api:
      image: excelazmin/smart-care-api:v1.0.0
      depends_on:
        - db
      environment:
        - DB_SERVER=147.139.1.59
        - DB_PORT=5432
        - DB_USER=postgres
        - PASSWORD=Excel-ASP@2022
        - DATABASE_NAME=SC+
      deploy:
        restart_policy:
          condition: on-failure
        labels:
            - "traefik.docker.network=traefik-public"
            - "traefik.enable=true"
            - "traefik.constraint-label=traefik-public"
            - "traefik.http.routers.scapi.rule=Host(`${API?Variable API not set}`)"
            - "traefik.http.routers.scapi.entrypoints=http"
            - "traefik.http.routers.scapi.middlewares=https-redirect"
            - "traefik.http.routers.scapi-https.rule=Host(`${API?Variable API not set}`)"
            - "traefik.http.routers.scapi-https.entrypoints=https"
            - "traefik.http.routers.scapi-https.tls=true"
            - "traefik.http.routers.scapi-https.tls.certresolver=le"
            - "traefik.http.services.scapi.loadbalancer.server.port=80"    
      networks:
        - traefik-public
        - sc-network   
  sc-web:
      image: excelazmin/smart-care-web:v1.0.0
      depends_on:
        - db
        - sc-api
      deploy:
        restart_policy:
          condition: on-failure
        labels:
            - "traefik.docker.network=traefik-public"
            - "traefik.enable=true"
            - "traefik.constraint-label=traefik-public"
            - "traefik.http.routers.scweb.rule=Host(`${SITE?Variable SITE not set}`)"
            - "traefik.http.routers.scweb.entrypoints=http"
            - "traefik.http.routers.scweb.middlewares=https-redirect"
            - "traefik.http.routers.scweb-https.rule=Host(`${SITE?Variable SITE not set}`)"
            - "traefik.http.routers.scweb-https.entrypoints=https"
            - "traefik.http.routers.scweb-https.tls=true"
            - "traefik.http.routers.scweb-https.tls.certresolver=le"
            - "traefik.http.services.scweb.loadbalancer.server.port=80"    
      networks:
        - traefik-public
        - sc-network 
       
    
networks:
  traefik-public:
    external: true
  sc-network:
    attachable: true

volumes:
  sc_data: 

```