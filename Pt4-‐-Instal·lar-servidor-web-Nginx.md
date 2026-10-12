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

## Comprovació de si el servidor Nginx funciona
Ens conectem desde la maquina local a la ip que toca i podem veure el contenidor nginx aixecat.
<img width="1158" height="431" alt="{C8F5AFDD-90EB-4BA6-BD5A-3A34DE4A08A9}" src="https://github.com/user-attachments/assets/d373c098-40f4-476b-9ad6-d07a4f445583" />

## Pujada d'arxius mitjançant FileZilla
Ens conectem al servidor posan la ip + usuari + contrasenya + port (22). Llavors podem crear directoris, moure fitxers, etc... Crearem un directori desde la maquina local com a exemple, la carpeta es test_file_zilla:

<img width="535" height="251" alt="{401896AA-9876-416C-BE62-A5F54F9A6FA0}" src="https://github.com/user-attachments/assets/731dbf7e-a730-41d0-996a-683c645217f0" />

<img width="582" height="218" alt="{3E55958D-2525-46A2-809B-21D0D60C5136}" src="https://github.com/user-attachments/assets/72912845-db0a-42fd-ac5f-d372d19468ad" />




