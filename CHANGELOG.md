# Historial de cambios

## [3.0.0] - 2026-12-08 · Entrega 3
### Agregado
- Workflow de GitHub Actions (`.github/workflows/ci.yml`): pruebas en Node 22 y 24 y prueba de integración con Docker Compose.
- Configuración de CircleCI (`.circleci/config.yml`): pruebas con reporte JUnit, construcción de la imagen, prueba con MySQL y artefacto de la imagen.
- Healthcheck del contenedor `tareas-app` en `docker-compose.yml`.
- Insignias de estado en el README y este historial de cambios.
### Cambiado
- Travis CI y Codeship se reemplazaron por GitHub Actions y CircleCI (Codeship fue retirado en enero de 2026).

## [2.0.0] - 2026-11-24 · Entrega 2
### Agregado
- Servidor Jenkins en contenedor (`jenkins/`) con Jenkins LTS, Java 21 y cliente Docker.
- `Jenkinsfile` con seis etapas: checkout, verificación, pruebas, imagen, despliegue y verificación.
- Credencial `mysql-password` para no escribir la contraseña en el pipeline.
### Cambiado
- Dockerfile de la aplicación dividido en etapas `test` y `produccion`.

## [1.0.0] - 2026-11-10 · Entrega 1
### Agregado
- Gestor de tareas: página web y API REST en Node.js/Express.
- Contenedores `tareas-app` y `tareas-db` (MySQL 8.4) comunicados por la red `tareas-net`.
- Pruebas automatizadas de la API y `docker-compose.yml`.
