# Instal·lació de Portainer amb Docker Compose

## 1. Crear el directori

```bash
sudo mkdir -p /opt/portainer


## 2. Entrar al directori

```bash
cd /opt/portainer

## 3. Crear el fitxer docker-compose.yml

```bash
sudo nano docker-compose.yml

Afegir aixo:

```bash
services:
  portainer:
    image: portainer/portainer-ce:latest
    container_name: portainer
    restart: always
    ports:
      - "8000:8000"
      - "9000:9000"
      - "9443:9443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data

volumes:
  portainer_data:

Desem amb Ctrl + O, premem Enter i sortim amb Ctrl + X.

## 4. Iniciar Portainer

```bash
sudo docker compose up -d

## 5.Comprovem que funciona

```bash
sudo docker ps

## 6.Accedim al port

```bash
HTTPS: https://localhost:9443
HTTP: http://localhost:9000

Si no esta desplegat en el nostre ordenador, en el lloc de localhost ficarem la ip de la maquina en el que esta desplegat



HTTP: [http://localhost:9000](http://localhost:9000/?utm_source=chatgpt.com)

