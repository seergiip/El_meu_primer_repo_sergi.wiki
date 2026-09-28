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