Crear el directori: mkdir -p /opt/portainer

Des del directori: cd /opt/portainer

Crear l'arxiu docker-compose.yml:
<img width="684" height="348" alt="image" src="https://github.com/user-attachments/assets/9bfc7a86-75c0-4ee1-947f-029e18bedc3a" />


- /var/run/docker.sock:/var/run/docker.sock: És el socket de Docker. Aquest muntatge dona accés a Portainer al motor de Docker que s'executa a la teva màquina. Sense això, Portainer no podria veure, crear ni gestionar els teus contenidors, imatges o xarxes.

- portainer_data:/data: Connecta la carpeta interna de Portainer (/data) amb un volum gestionat per Docker anomenat portainer_data. Aquí s'emmagatzemen els usuaris, contrasenyes i configuracions de Portainer per tal que perdurin en el disc dur.

- volumes: (al final del fitxer): Declara el volum de dades portainer_data a nivell global perquè Docker Compose el creï automàticament si no existeix.

docker compose up -d

Quan entreu al servei a través del navegador, recordeu que per poder buscar el token que us demana, cal executar la següent comanda:

docker logs portainer | grep setup_token


Per obrir el Portainer:
- Al navegador: https://ip_servidor:9443
- Per veure ip al servidor: ip a
- Crear usuari si no existeix. El meu es "admin" i "adminadmin1234".
