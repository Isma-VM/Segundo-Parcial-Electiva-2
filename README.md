# Segundo-Parcial-Electiva-2
# Laboratorio de Ansible con Docker

## Objetivo de la práctica

El objetivo de este laboratorio es aprender a utilizar **Ansible** para administrar
servidores de forma automatizada, utilizando contenedores **Docker** como hosts de
prueba. Se busca practicar conceptos fundamentales de Ansible como:

- La configuración de un inventario (`inventory.ini`).
- La verificación de conectividad con el módulo `ping`.
- La creación de playbooks con tareas de gestión de archivos y directorios.
- El uso de variables de hechos (`facts`) como el hostname y el sistema operativo.
- El uso de bucles (`loop`) para repetir tareas.
- El uso de condicionales (`when`) para ejecutar tareas según ciertas condiciones.

## Estructura del proyecto

```text
ansible-lab/
├── docker-compose.yml
├── inventory.ini
├── playbook.yml
└── README.md
```

## Requisitos previos

- Docker y Docker Compose instalados.
- Ansible instalado en la máquina anfitriona.

## Comandos para iniciar los contenedores

Levantar los servidores definidos en `docker-compose.yml`:

```bash
docker compose up -d
```

Verificar que ambos contenedores estén corriendo:

```bash
docker ps
```

Instalar Python en cada contenedor (necesario para que Ansible pueda gestionarlos):

```bash
docker exec -it server1 bash -c "apt update && apt install -y python3"
docker exec -it server2 bash -c "apt update && apt install -y python3"
```

## Comprobar la conexión con Ansible

```bash
ansible docker -i inventory.ini -m ping
```

## Comando para ejecutar el playbook

```bash
ansible-playbook -i inventory.ini playbook.yml
```

## Tareas que ejecuta el playbook

1. Muestra el nombre del host de cada servidor.
2. Muestra el sistema operativo de cada servidor.
3. Crea el directorio `/tmp/ansible-demo`.
4. Crea el archivo `info.txt` dentro de ese directorio.
5. Escribe en `info.txt` el nombre del servidor y su sistema operativo.
6. Crea, mediante un `loop`, los directorios `logs`, `backup` y `config` dentro de
   `/tmp/ansible-demo`.
7. Muestra un mensaje únicamente cuando el sistema operativo es Ubuntu (usando `when`).

## Captura de pantalla de la ejecución exitosa

> Agregar aquí la captura de pantalla (`playbook-run.png`) mostrando la salida del
> comando `ansible-playbook -i inventory.ini playbook.yml` con el resultado `ok` /
> `changed` para todas las tareas y `failed=0` en el resumen (`PLAY RECAP`).

```markdown
![Ejecución exitosa del playbook](./playbook-run.png)
```

## Limpieza del entorno

Para detener y eliminar los contenedores al finalizar:

```bash
docker compose down
```
