## 1. Descàrrega:

* Proxmox VE 9.2 ISO
* VMware Workstation Pro 25H
* Ubuntu Server 26.04
* Docker

## 2. Desplega Ubuntu Server:

Crea una màquina virtual a **VMware Workstation**, instal·la Ubuntu Server i activa **OpenSSH Server**.

Comprovar la IP:

```bash
ip a
```

Per a connectar-se amb SSH:

```bash
ssh nom_usuari@IP_DE_LA_MAQUINA
```

## 3. Instal·lar Docker

Actualitza els paquets i instal·la Docker:

```bash
sudo apt update
sudo apt install docker.io docker-compose-v2 -y
```

Comprova la instal·lació:

```bash
docker --version
docker compose version
```

Activar Docker:

```bash
sudo systemctl enable --now docker
```

## 4. Configurar Nginx

Crea els directoris:

```bash
sudo mkdir -p /opt/nginx-server/html
cd /opt/nginx-server
```

Dona permisos d'edició per a poder alterar el contingut de la carpeta:

```bash
sudo chown -R $(whoami):$(whoami) html
//$(whoami) es equivalent al nom d'usuari, d'aquesta manera es detecta automaticament
```

Crear el fitxer `docker-compose.yml`:

```bash
sudo nano docker-compose.yml
```

Contingut docker-compose.yml :

```yaml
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

Creem una pàgina de prova:

```bash
echo '<h1>Servidor Nginx funcionant!</h1>' html/index.html
```

Valida i inicia Nginx:

```bash
sudo docker compose config
sudo docker compose up -d
```

Comprovar que funciona:

```bash
sudo docker ps
```

Finalment, accedir des del navegador a:

```text
http://IP_DE_LA_MAQUINA
```




