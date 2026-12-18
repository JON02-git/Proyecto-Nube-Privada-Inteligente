# BG-14 · Despliegue reproducible del servidor base

Documentación inicial de la historia **BG-14: Despliegue reproducible del servidor base con Docker Compose**.

## Requisitos previos

- Servidor Debian actualizado con acceso por SSH.
- Docker Engine y el plugin Docker Compose instalados.
- Repositorio del proyecto clonado en el servidor.

## Pasos de despliegue

1. Crear la red interna del proyecto.
2. Revisar la configuración de los servicios base.
3. Ejecutar `docker compose up -d`.
4. Comprobar que los contenedores están en ejecución con `docker compose ps`.

## Verificación

- [ ] Los servicios base arrancan sin pasos manuales no documentados.
- [ ] La red interna permite la comunicación entre los servicios.
- [ ] El procedimiento incluye requisitos previos y comandos de verificación.