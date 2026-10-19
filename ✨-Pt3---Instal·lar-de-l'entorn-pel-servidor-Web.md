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