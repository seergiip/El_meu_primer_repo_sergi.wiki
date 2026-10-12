# Documentació
> Seguirem la documentació feta pel professor, que és la següent:

Crear el directori: `mkdir -p /opt/nginx-server`

Des del directori: `cd /opt/nginx-server`

Crear el directori: `mkdir -p html`

Crear l'arxiu `docker-compose.yml`:

```
services:
  web:
    image: nginx:latest
    container_name: nginx-web
    ports:
      - "80:80"
      - "443:443"
    restart: always
    volumes:
      - ./html:/usr/share/nginx/html
```

I per últim, donar permisos a la carpeta `html`:

`sudo chown -R your_username:your_username /path/to/directory`

## Instalation of Docker
Fem l'instal·lació de docker seguin els pasos de: https://docs.docker.com/engine/install/ubuntu/

Verificació de que la instal·lació és la correcta:
<img width="645" height="175" alt="{CA7F8216-7285-484B-A5C8-80487CE84541}" src="https://github.com/user-attachments/assets/2ffdbf0a-4d30-4f50-a7d3-d3937b09efd7" />
