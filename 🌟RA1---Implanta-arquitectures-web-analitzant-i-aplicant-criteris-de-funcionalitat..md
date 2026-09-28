# Ubuntu Server + Docker + Nginx

## 1. Descàrregues

* Proxmox VE 9.2 ISO
* VMware Workstation Pro 25H
* Ubuntu Server 26.04
* Docker

## 2. Desplegar Ubuntu Server

Crear una màquina virtual a **VMware Workstation**, instal·lar Ubuntu Server i activar **OpenSSH Server**.

Comprovar la IP:

```bash
ip a
```

Connectar-se per SSH:

```bash
ssh nom_usuari@IP_DE_LA_MAQUINA
```

## 3. Instal·lar Docker

Actualitzar els paquets i instal·lar Docker:

```bash
sudo apt update
sudo apt install docker.io docker-compose-v2 -y
```

Comprovar la instal·lació:

```bash
docker --version
docker compose version
```

Activar Docker:

```bash
sudo systemctl enable --now docker
```

## 4. Configurar Nginx

Crear els directoris:

```bash
sudo mkdir -p /opt/nginx-server/html
cd /opt/nginx-server
```

Donar permisos:

```bash
sudo chown -R $(whoami):$(whoami) html
```

Crear el fitxer `docker-compose.yml`:

```bash
sudo nano docker-compose.yml
```

Contingut:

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

Crear una pàgina de prova:

```bash
echo '<h1>Servidor Nginx funcionant!</h1>' > html/index.html
```

Validar i iniciar Nginx:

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




