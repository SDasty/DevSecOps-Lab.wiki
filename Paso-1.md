# PASO 1: Preparación del Entorno
## 1.1 Actualizar el sistema Ubuntu/Linux
`sudo apt update && sudo apt upgrade -y`
## 1.2 Instalar Docker y Docker Compose
## Instalar curl
`sudo apt install curl`
## Instalar Docker
`curl -fsSL https://get.docker.com -o get-docker.sh`

`sudo sh get-docker.sh`

##  Agregar usuario al grupo docker
`sudo usermod -aG docker $USER`

##  Instalar Docker Compose
`sudo apt install docker-compose -y`

##  Verificar instalación
`docker --version`

`docker-compose --version`