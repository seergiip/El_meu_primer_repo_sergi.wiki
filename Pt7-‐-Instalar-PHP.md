A l'acabar la instal·lació del servidor PHP, hauríem de tenir una estructura de carpetes i fitxers com la següent:

<img width="679" height="333" alt="image" src="https://github.com/user-attachments/assets/7d0be434-e5de-4f2c-ae2e-9aa16bd10d99" />

L'arxiu /opt/php/Dockerfile ens serveix per instalar les dependències que ens facin falta per al nostre contenidor. En aquest cas PDO i mysqli.

<img width="447" height="61" alt="image" src="https://github.com/user-attachments/assets/c61487f1-f4af-4b65-a876-3acc648d3130" />

Creeu també les carpetes /php i /php/src, i dintre de la /php :

docker-compose.yml

<img width="279" height="231" alt="image" src="https://github.com/user-attachments/assets/f5e4e684-e885-412e-bf62-055b1f617a7c" />

Arxiu .env cal adaptar els noms als vostres:

<img width="281" height="98" alt="image" src="https://github.com/user-attachments/assets/489bdf76-8267-4680-8b38-cabbc730a7f5" />

Recordeu: Un cop creat el contenidor l'heu d'afegir a la mateixa xarxa que la resta de contenidors (nginx, mysql, phpmyadmin).

Seguidament, cal que modifiqueu el docker-compose de nginx, per tal que pugui accedir als fitxers php i cridar les funcions.

<img width="494" height="284" alt="image" src="https://github.com/user-attachments/assets/45cc2a38-88d5-424d-bc59-d23ec0197c06" />

Creeu l'arxiu de configuració default.conf amb el següent codi que li dirà a nginx cap a on llençar les crides del servidor:

<img width="527" height="477" alt="image" src="https://github.com/user-attachments/assets/b262becb-72c9-4d76-8d31-2d961f438fc0" />

Finalment torneu a aixecar el contenidor de nginx amb els nous canvis. docker compose up -d. Si fes falta, feu servir el flag --force-recreate.

