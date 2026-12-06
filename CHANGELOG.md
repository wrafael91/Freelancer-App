# Changelog

Todos los cambios importantes de Freelancer-App se registran en este archivo.

El formato sigue [Keep a Changelog 1.1.0](https://keepachangelog.com/es-ES/1.1.0/)
y el proyecto usa [versionado semántico 2.0.0](https://semver.org/lang/es/):

- **MAYOR**: cambios incompatibles en la forma de ejecutar o desplegar la aplicación.
- **MENOR**: funcionalidades nuevas compatibles con lo anterior (cada entrega del curso).
- **PARCHE**: correcciones que no agregan funcionalidad.

Cada versión tiene una etiqueta anotada en GitHub (`vX.Y.Z`) que apunta al último commit de esa entrega.

## [1.2.0] - 2026-12-05

Entrega 3 del curso Integración Continua: plataforma integrada con contenedores, Jenkins y dos servicios de CI en la nube.

### Agregado
- CircleCI como segundo servicio de CI en la nube, en lugar de Codeship (`.circleci/config.yml`): job `build-and-test` en una máquina virtual Linux y job `publish-backend`, que publica la imagen del backend en Docker Hub (`wrmp25/freelancer-app-backend`) con las etiquetas `sha-<commit>`, `latest` y `1.2.0` (`94b796a`).
- GitHub Actions como primer servicio de CI en la nube, en lugar de Travis CI: el workflow ahora también corre con etiquetas `vX.Y.Z` y a mano (`workflow_dispatch`), guarda el resultado de la prueba como artefacto y escribe un resumen del run (`5366c7a`).
- Jenkins etiqueta las dos imágenes también con el SHA corto del commit (`sha-xxxxxxx`), igual que CircleCI, y archiva `resultados/prueba-comunicacion.log` en cada build (`f3cdca1`).
- `CHANGELOG.md` con el historial de las tres entregas y etiquetas de versión en GitHub (`0898f5b`).

### Cambiado
- Versión de la aplicación e imágenes locales: `1.0.0` → `1.2.0` (`backend/package.json`, `docker-compose.yml`, `Jenkinsfile`) (`f3cdca1`).
- GitHub Actions construye las dos imágenes con `docker compose build`, igual que Jenkins y CircleCI (`5366c7a`).
- README con las tres herramientas, diagrama del flujo completo y enlace a la imagen publicada (`0898f5b`).
- GitHub Actions usa `actions/checkout@v6` y `actions/upload-artifact@v6`, que corren en Node.js 24, en lugar de las v4 sobre Node.js 20, que GitHub marcó como obsoleto (`78da81d`).

### Corregido
- CircleCI verifica que existan `DOCKERHUB_USERNAME` y `DOCKERHUB_TOKEN` antes de publicar. El primer pipeline falló con `invalid reference format` porque el contexto `dockerhub` no existía y las variables llegaron vacías (`477603c`).
- Se restauró la clave `token` en la respuesta de `POST /api/auth/register` después del fallo provocado al renombrarla a `accessToken`: las tres herramientas marcaron el build en rojo y CircleCI no publicó la imagen (`36a3f8f` rompe, `3a7a479` corrige con `git revert`).

## [1.1.0] - 2026-11-21

Entrega 2: Jenkins como gestor de integración continua.

### Agregado
- Jenkins en contenedor (`jenkins/`): imagen `jenkins/jenkins:lts` con cliente de Docker, Buildx y Compose, lista de plugins y volumen `jenkins_home` (`074cc52`).
- `Jenkinsfile` con las etapas Checkout, Build y Test, bloque `post` (`success`, `fixed`, `failure`, `cleanup`) y disparo por Poll SCM cada ~2 minutos (`074cc52`).
- El `.env` del build se arma desde credenciales de Jenkins (`freelancer-mongo`, `freelancer-jwt-secret`) (`074cc52`).
- Dockerfile propio para MongoDB, para que el pipeline construya las dos imágenes (`1bbbd26`).

### Cambiado
- `scripts/prueba-comunicacion.sh` acepta `API_URL` (Jenkins usa `http://host.docker.internal:5000`) y extrae el token con `sed`, sin depender de Node (`074cc52`).

### Corregido
- Se restauró el host `mongo` en `MONGODB_URI` después del fallo provocado con el host `mongodb` (`94e0419` rompe, `f3b66bc` corrige).

## [1.0.0] - 2026-11-07

Entrega 1: dos contenedores Docker comunicados entre sí.

### Agregado
- Dockerfile del backend con imagen `node:20.18.0-alpine3.20` fija, usuario sin privilegios, `HEALTHCHECK` y `.dockerignore` (`5894251`).
- `docker-compose.yml` con los servicios `backend` y `mongo`, red `freelancer-net`, volumen persistente, healthcheck y `depends_on` con `service_healthy`, más `.env.example` sin secretos (`3d661ff`).
- Prueba de comunicación `scripts/prueba-comunicacion.sh` (DNS de `mongo`, health, escritura, lectura y verificación en Mongo) y workflow de GitHub Actions que construye las imágenes y la ejecuta (`557f63e`).
- README con arquitectura, comandos y prueba de comunicación (`7fb2cc7`).

### Corregido
- Backend: script `start`, endpoint `/api/health` y log de conexión sin credenciales (`06d2a1d`).
- Fin de línea LF forzado en los scripts `.sh` para que corran en Linux desde Windows (`3f52a6c`).

## [0.1.0] - 2025-05-17

Aplicación original, antes del curso.

### Agregado
- API Express con MongoDB (Mongoose): autenticación con JWT y CRUD de servicios.
- Chat en tiempo real con Socket.IO (usuarios conectados, indicador de escritura).
- Frontend React con login, registro, rutas privadas, formulario y lista de servicios y perfil de usuario.

[1.2.0]: https://github.com/wrafael91/Freelancer-App/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/wrafael91/Freelancer-App/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/wrafael91/Freelancer-App/compare/v0.1.0...v1.0.0
[0.1.0]: https://github.com/wrafael91/Freelancer-App/releases/tag/v0.1.0
