**Editing /root/portainer-compose/docker-compose.yml**


```
services:   
  portainer:
    image: portainer/portainer-ce:latest
    command: -H unix:///var/run/docker.sock
    restart: always
    dns:
     - 192.168.50.250
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data2:/data
    labels:
      traefik.enable: true
      traefik.http.routers.portainer-r.entryPoints: https
      traefik.http.routers.portainer-r.rule: Host(`portainer.cameronxdx.net`)
      traefik.http.routers.portainer-r.tls: true
      traefik.http.routers.portainer-r.tls.certResolver: le
      traefik.http.services.portainer-svc.loadBalancer.server.port: 9000
      traefik.docker.network: "Container Communication"
    networks:
      traefik_default:
      traefik_network:
        ipv4_address: 192.168.50.230
networks:
 traefik_default:
  name: Container Communication
  external: true
 traefik_network:
  external: true
  name: Production Network


volumes:
  portainer_data2: 
   external: true

```

**Editing /var/opt/traefik/traefik.yml**

```
global:
 checkNewVersion: true
 sendAnonymousUsage: false

serversTransport:
  insecureSkipVerify: true

entryPoints:
  http:
    address: "192.168.50.217:80"
  https:
    address: "192.168.50.217:443"
    http:
      tls:
        certResolver:

certificatesResolvers:
  le:
    acme:
      email: cameronxdx9@gmail.com
      storage: /etc/traefik/acme.json
      caServer: 'https://acme-staging-v02.api.letsencrypt.org/directory'
      httpChallenge:
        # used during the challenge
        entryPoint: http

providers:
  docker: 
    endpoint: unix:///var/run/docker.sock
    exposedByDefault: false
    network: "Container Communication"
  file:
    directory: /etc/traefik/rules/
    watch: true



api:
  dashboard: true
  insecure: false

log:
  level: INFO

```