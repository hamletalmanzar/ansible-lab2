# Práctica Ansible - Automatización en 5 servidores con Docker

## Objetivo
Usar Ansible para automatizar la configuración de 5 servidores Ubuntu creados con Docker: actualización de paquetes, creación de usuario, creación de directorios/archivos e instalación de aplicaciones.

## Estructura
- `Dockerfile`: imagen de Ubuntu con SSH server y usuario `ansible` con sudo sin password.
- `docker-compose.yml`: define los 5 servicios (servidores).
- `inventory.ini`: inventario de los 5 servidores.
- `ansible.cfg`: configuración de Ansible (ignora advertencia de SSH host key).
- `playbook.yml`: automatiza las tareas solicitadas.

## Comandos para levantar los servidores

```bash
docker compose up -d
docker ps
```

## Comando para probar la conexión

```bash
ansible servers -m ping
```

## Comando para ejecutar el playbook

```bash
ansible-playbook playbook.yml
```

## Tareas automatizadas por el playbook
- Actualización de paquetes APT
- Creación del usuario `itla`
- Creación de la carpeta `app`
- Creación del archivo `hola.txt` dentro de `app`
- Instalación de `cowsay` y `htop`

## Captura de la ejecución exitosa
![Ejecución exitosa](captura-ejecucion.png)
