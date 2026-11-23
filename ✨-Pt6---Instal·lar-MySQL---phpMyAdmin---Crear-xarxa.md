# Instal·lació de MySQL i phpMyAdmin amb Docker i Portainer

## 1. Objectiu

L'objectiu de la pràctica és instal·lar MySQL amb Docker, crear una xarxa Docker des de Portainer i connectar-hi phpMyAdmin per administrar la base de dades des del navegador.

## 2. Connexió al servidor mitjançant SSH

Ens connectem a la màquina virtual des del terminal:

    ssh nomusuari@ip_virtualmachine


## 3. Creació de la carpeta del projecte

Creem la carpeta on guardarem el fitxer de configuració:

    mkdir -p ~/docker/mysql-phpmyadmin

Accedim a la carpeta:

    cd ~/docker/mysql-phpmyadmin

## 4. Creació del fitxer docker-compose.yml

Creem el fitxer amb l'editor nano:

    nano docker-compose.yml

Introduïm aquesta configuració:

    services:
      mysql:
        image: mysql:latest
        container_name: mysql-container
        restart: always
        environment:
          MYSQL_ROOT_PASSWORD: 1234
          MYSQL_DATABASE: my_miaudatabase
        ports:
          - "3306:3306"
        volumes:
          - mysql_data:/var/lib/mysql

    volumes:
      mysql_data:

Guardem el fitxer amb `Ctrl + O`, premem `Enter` i eixim amb `Ctrl + X`.

### Explicació de la configuració

- `image`: imatge de MySQL que utilitzarem.
- `container_name`: nom assignat al contenidor.
- `restart: always`: reinicia el contenidor automàticament si s'atura.
- `MYSQL_ROOT_PASSWORD`: contrasenya de l'usuari administrador.
- `MYSQL_DATABASE`: nom de la base de dades que es crea inicialment.
- `ports`: publica el port 3306.
- `volumes`: permet conservar les dades encara que el contenidor s'elimine.

## 5. Inici de MySQL

Des de la carpeta del projecte, iniciem el contenidor:

    sudo docker compose up -d

Comprovem que està funcionant:

    sudo docker ps

Per consultar els registres:

    sudo docker logs mysql-container

## 6. Comprovació de la base de dades MySQL

Entrem al contenidor:

    sudo docker exec -it mysql-container mysql -u root -p

Introduïm la contrasenya `1234`.

Comprovem que la base de dades existeix:

    SHOW DATABASES;

També podem consultar els usuaris root:

    SELECT user, host FROM mysql.user WHERE user = 'root';

Eixim amb:

    exit;

## 7. Inici de Portainer

Portainer ja estava instal·lat a la màquina virtual, però el contenidor estava aturat.

Accedim a la carpeta de Portainer:

    cd /opt/portainer

Iniciem el servei:

    sudo docker compose up -d

Comprovem que està actiu:

    sudo docker ps

Accedim des del navegador:

    http://IP_DE_LA_VM:9000

He utilitzat el port 9000 perquè l'accés mitjançant HTTPS al port 9443 donava error.

## 8. Recuperació de la contrasenya de Portainer

Com que no recordàva la contrasenya d'administrador, la reestableixo:

Primer, comprovem els volums:

    sudo docker volume ls

Identifiquem el volum de Portainer:

    portainer_portainer_data

Executem l'eina de recuperació:

    sudo docker run --rm -v portainer_portainer_data:/data portainer/helper-reset-password

L'eina genera una nova contrasenya d'administrador.

Finalment, iniciem Portainer:

    sudo docker start portainer

## 9. Creació de la xarxa Docker des de Portainer

Una vegada dins de Portainer:

1. Entrem a l'apartat Networks.
2. Premem Add network.
3. Introduïm el nom `xarxa_web`.
4. Seleccionem el controlador `bridge`.
5. Creem la xarxa.

Aquesta xarxa permet que els contenidors connectats es comuniquen entre ells.

## 10. Connexió de MySQL a xarxa_web

Connectem el contenidor MySQL a la xarxa creada:

    sudo docker network connect xarxa_web mysql-container

Podem comprovar les xarxes disponibles:

    sudo docker network ls

I inspeccionar la xarxa:

    sudo docker network inspect xarxa_web

## 11. Instal·lació de phpMyAdmin

Creem el contenidor phpMyAdmin amb el comandament següent:

    sudo docker run -d \
      --name phpmyadmin \
      --restart always \
      --network xarxa_web \
      -p 8080:80 \
      -e PMA_HOST=mysql-container \
      -e PMA_PORT=3306 \
      phpmyadmin:latest

### Explicació de la configuració

- `-d`: executa el contenidor en segon pla.
- `--name phpmyadmin`: assigna el nom al contenidor.
- `--restart always`: permet que es reinicie automàticament.
- `--network xarxa_web`: connecta phpMyAdmin a la xarxa de MySQL.
- `-p 8080:80`: publica phpMyAdmin al port 8080 de la màquina virtual.
- `PMA_HOST=mysql-container`: indica quin és el servidor MySQL.
- `PMA_PORT=3306`: indica el port de MySQL.
- `phpmyadmin:latest`: imatge utilitzada.

## 12. Accés a phpMyAdmin

Obrim el navegador i introduïm:

    http://192.168.1.129:8080

Introduïm les dades següents:

| Camp | Valor |
|---|---|
| Servidor | `mysql-container` |
| Usuari | `root` |
| Contrasenya | `1234` |

Una vegada iniciada la sessió, podem accedir a la base de dades `my_miaudatabase`.

## 13. Comprovació de la connexió entre phpMyAdmin i MySQL

Primer comprovem que phpMyAdmin pot resoldre el nom del contenidor MySQL:

    sudo docker exec -it phpmyadmin sh -c 'getent hosts mysql-container'

Després comprovem la connexió directament des del contenidor phpMyAdmin:

    sudo docker exec -it phpmyadmin php -r '$m = new mysqli("mysql-container", "root", "1234", "my_miaudatabase"); echo $m->connect_error ?: "CONNEXIO CORRECTA";'

El resultat obtingut ha de ser:

    CONNEXIO CORRECTA

Això confirma que la connexió entre els dos contenidors funciona correctament.

## 14. Errors trobats i possibles solucions

### Error 1. La xarxa xarxa_web no existeix

Missatge:

    network xarxa_web not found

Motiu: s'intentava connectar un contenidor a una xarxa que encara no s'havia creat.

Solució: crear primer la xarxa des de Portainer i després connectar-hi el contenidor:

    sudo docker network connect xarxa_web mysql-container

### Error 2. Portainer no estava en funcionament

Problema: no podíem accedir a Portainer des del navegador.

Motiu: el contenidor estava aturat.

Solució:

    cd /opt/portainer
    sudo docker compose up -d

### Error 3. No recordàva la contrasenya de Portainer

Problema: no poder iniciar sessió.

Solució: utilitzar l'eina de recuperació de contrasenya amb el volum correcte:

    sudo docker run --rm -v portainer_portainer_data:/data portainer/helper-reset-password

### Error 4. Error d'accés a Portainer mitjançant HTTPS

Problema: l'accés al port 9443 donava error.

Solució: utilitzar el port 9000:

    http://IP_DE_LA_VM:9000


### Error 5. El contenidor ja existeix

Possible missatge:

    Conflict. The container name is already in use

Motiu: s'intenta crear un contenidor amb un nom que ja està utilitzat.

Solució: comprovar els contenidors existents:

    sudo docker ps -a

Si el contenidor ja existeix i només està aturat, podem iniciar-lo:

    sudo docker start nom_del_contenidor

### Error 6. El port ja està ocupat

Possible missatge:

    port is already allocated

Motiu: un altre servei o contenidor ja utilitza el port 3306 o 8080.

Solució: comprovar els contenidors en execució:

    sudo docker ps

Si cal, es pot utilitzar un altre port extern que estiga lliure.

## 15. Comandes útils

| Acció | Comandament |
|---|---|
| Veure contenidors actius | `sudo docker ps` |
| Veure tots els contenidors | `sudo docker ps -a` |
| Veure xarxes | `sudo docker network ls` |
| Inspeccionar una xarxa | `sudo docker network inspect xarxa_web` |
| Veure volums | `sudo docker volume ls` |
| Consultar registres de MySQL | `sudo docker logs mysql-container` |
| Consultar registres de phpMyAdmin | `sudo docker logs phpmyadmin` |
| Iniciar un contenidor | `sudo docker start nom_contenidor` |
| Aturar un contenidor | `sudo docker stop nom_contenidor` |