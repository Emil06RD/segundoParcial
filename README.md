# Laboratorio de Ansible con Docker

## Objetivo de la práctica

Utilizar Ansible para administrar dos servidores Ubuntu ejecutados como contenedores Docker. El playbook obtiene información de cada servidor, crea archivos y directorios, utiliza un loop y ejecuta una tarea condicional únicamente cuando el sistema operativo es Ubuntu.

## Estructura del proyecto

```text
ansible-lab/
├── docker-compose.yml
├── inventory.ini
├── playbook.yml
└── README.md
```

## Requisitos

- Docker y Docker Compose.
- Ansible instalado en el equipo de control.
- La colección de Docker para Ansible, si no está instalada:

```bash
ansible-galaxy collection install community.docker
```

## Iniciar los contenedores

Desde la carpeta `ansible-lab`, ejecutar:

```bash
docker compose up -d
```

Verificar que los contenedores estén activos:

```bash
docker ps
```

## Instalar Python en los contenedores

Python es necesario para que Ansible pueda ejecutar sus módulos dentro de los contenedores.

```bash
docker exec -it server1 bash
apt update
apt install -y python3
exit
```

```bash
docker exec -it server2 bash
apt update
apt install -y python3
exit
```

## Comprobar la conexión con Ansible

```bash
ansible docker -i inventory.ini -m ping
```

Los dos servidores deben responder con `SUCCESS` y `pong`.

## Ejecutar el playbook

```bash
ansible-playbook -i inventory.ini playbook.yml
```

El playbook realiza las siguientes tareas en ambos servidores:

- Muestra el nombre del host.
- Muestra el sistema operativo.
- Crea el directorio `/tmp/ansible-demo`.
- Crea el archivo `/tmp/ansible-demo/info.txt`.
- Escribe el nombre del servidor y el sistema operativo en el archivo.
- Crea mediante un loop los directorios `logs`, `backup` y `config`.
- Muestra un mensaje únicamente si el sistema operativo es Ubuntu.

## Verificar los archivos creados

```bash
docker exec server1 find /tmp/ansible-demo -maxdepth 2 -print
docker exec server1 cat /tmp/ansible-demo/info.txt

docker exec server2 find /tmp/ansible-demo -maxdepth 2 -print
docker exec server2 cat /tmp/ansible-demo/info.txt
```

## Captura de la ejecución exitosa

Guarda tu captura en el repositorio con el nombre `captura-playbook.png` y elimina esta nota.

![Ejecución exitosa del playbook](captura-playbook.png)

## Subir el proyecto a GitHub

```bash
git init
git add .
git commit -m "Agregar laboratorio de Ansible con Docker"
git branch -M main
git remote add origin URL_DEL_REPOSITORIO
git push -u origin main
```

## Enlace del repositorio

Pegar aquí el enlace de GitHub:

```text
https://github.com/USUARIO/ansible-lab
```
