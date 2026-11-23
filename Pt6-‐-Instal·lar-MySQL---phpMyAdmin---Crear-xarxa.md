En aquesta pràctica només us donaré el docker-compose.yml i unes poques indicacions:

Un cop hagueu creat el contenidor de MySQL haureu de crear des de Portainer una xarxa on ficar NGINX i MySQL.
Un cop hagueu instal·lat MySQL us tocarà instalar phpMyAdmin.
Per poder afegir un contenidor a la xarxa haureu de fer servir la comanda docker network...

<img width="686" height="349" alt="image" src="https://github.com/user-attachments/assets/d96fac30-f81c-4ff4-b22b-de50cda36ce2" />

## Anotacions i configuració:
mysql_data: Si es deixa en blanc el crea automàticament.

<img width="375" height="214" alt="image" src="https://github.com/user-attachments/assets/48f62756-d31e-4919-bf66-4719fdbaae9e" />

----
# MySQL

Creem la carpeta on guardarem el projecte i hi entrem. Després obrim l'editor per crear el fitxer `docker-compose.yml`.
```
sudo mkdir -p /opt/mysql
cd /opt/mysql
sudo nano docker-compose.yml
```

Contingut del fitxer:
```
services:
  mysql:
    image: mysql:latest
    container_name: mysql-container
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: la_teva_contrasenya_root_molt_segura
      MYSQL_DATABASE: my_database
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

volumes:
  mysql_data:
```

Explicació de cada línia:
- `services`: llista dels contenidors que volem crear.
- `mysql`: nom del servei dins del compose.
- `image: mysql:latest`: imatge que es descarrega, l'última versió de MySQL.
- `container_name`: nom que tindrà el contenidor (`mysql-container`). Després el farem servir per connectar-lo des d'altres contenidors.
- `restart: always`: el contenidor es reinicia sol si falla o si es reinicia el servidor.
- `MYSQL_ROOT_PASSWORD`: contrasenya de l'usuari `root`. S'ha de canviar per una de pròpia.
- `MYSQL_DATABASE`: base de dades que es crea automàticament en arrencar (`my_database`).
- `ports: "3306:3306"`: connecta el port 3306 del servidor amb el 3306 del contenidor (port per defecte de MySQL).
- `volumes: mysql_data:/var/lib/mysql`: guarda les dades de MySQL en un volum, així no es perden si s'elimina el contenidor.
- `volumes: mysql_data:` (final): declara el volum. Si es deixa en blanc, Docker el crea automàticament.

Aixequem el contenidor en segon pla (`-d`):
```
sudo docker compose up -d
```

## Xarxa
Entrar en Portainer.
Networks → Add network.
Nom: `xarxa`. Driver: bridge.
Create the network.

Una xarxa de tipus `bridge` permet que els contenidors que hi estan connectats es comuniquin entre ells pel nom (per exemple, `mysql-container`) sense haver d'usar IPs.

## phpMyAdmin
Igual que abans, creem la carpeta i el fitxer del projecte:
```
sudo mkdir -p /opt/phpmyadmin
cd /opt/phpmyadmin
sudo nano docker-compose.yml
```

Contingut del fitxer:
```
services:
  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    container_name: phpmyadmin
    restart: always
    environment:
      PMA_HOST: mysql-container
      PMA_PORT: 3306
    ports:
      - "8081:80"
    networks:
      - xarxa

networks:
  xarxa:
    external: true
```
Aixo ha de ser en cada docker compose per a que es conectin automaticament a la xarxa.
```
 networks:
      - xarxa

networks:
  xarxa:
    external: true
```

Aixequem el contenidor (la xarxa ha d'existir abans, sinó donarà error):
```
sudo docker compose up -d
```
Comprovem que els tres contenidors apareixen a la secció `Containers` de la xarxa:
```
sudo docker network inspect xarxa
```

## Comprovació
Obrim el navegador i entrem a `http://IP_DEL_SERVIDOR:8081`.
- Usuari: `root`
- Contrasenya: la de `****`

Hauria d'aparèixer la base de dades `my_database`.