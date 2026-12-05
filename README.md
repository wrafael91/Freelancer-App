# Freelancer-App

[![GitHub Actions](https://github.com/wrafael91/Freelancer-App/actions/workflows/docker-ci.yml/badge.svg)](https://github.com/wrafael91/Freelancer-App/actions/workflows/docker-ci.yml)
[![CircleCI](https://dl.circleci.com/status-badge/img/gh/wrafael91/Freelancer-App/tree/main.svg?style=shield)](https://dl.circleci.com/status-badge/redirect/gh/wrafael91/Freelancer-App/tree/main)

Plataforma para publicar y contratar servicios freelance (React + Express + MongoDB).
Proyecto del curso **Integración Continua (Poligran)**, versión actual **1.2.0** (ver [CHANGELOG.md](CHANGELOG.md)):

| Entrega | Qué agrega | Versión |
|---|---|---|
| 1 | Dos contenedores Docker comunicados por nombre de servicio | `v1.0.0` |
| 2 | Jenkins en contenedor con pipeline como código (`Jenkinsfile`) | `v1.1.0` |
| 3 | Dos servicios de CI en la nube (GitHub Actions y CircleCI) y publicación de la imagen en Docker Hub | `v1.2.0` |

| Contenedor | Servicio | Papel | Imagen |
|---|---|---|---|
| 1 | `backend` | API REST Express + Socket.IO | `node:20.18.0-alpine3.20` (Dockerfile propio) |
| 2 | `mongo` | Base de datos MongoDB con volumen persistente | `mongo:7.0.14` (Dockerfile propio) |

## Arquitectura

```mermaid
flowchart LR
    U[Cliente / curl] -- "HTTP :5000" --> B
    subgraph RED["Red Docker: freelancer-net (bridge)"]
        B["backend<br/>Express :5000"] -- "mongodb://mongo:27017" --> M[("mongo<br/>MongoDB :27017")]
    end
    M --- V[("Volumen<br/>freelancer-mongo-data")]
```

- El backend se conecta a Mongo usando el **nombre del servicio** (`mongo`), resuelto por el DNS interno de Docker. No se usa `localhost` ni IP fija.
- Mongo **no publica puertos al host**: solo es accesible desde la red `freelancer-net`.
- `depends_on` con `condition: service_healthy` hace que el backend arranque cuando Mongo ya responde.

## Estructura

```
Freelancer-App/
├── backend/                 # Contenedor 1
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── package.json
│   └── src/
├── frontend/                # React (fuera del alcance de esta entrega)
├── mongo/                   # Contenedor 2
│   └── Dockerfile
├── scripts/
│   └── prueba-comunicacion.sh
├── jenkins/                 # Jenkins en contenedor (Entrega 2)
├── Jenkinsfile              # Pipeline de Jenkins
├── .github/workflows/
│   └── docker-ci.yml        # CI en la nube 1: GitHub Actions
├── .circleci/
│   └── config.yml           # CI en la nube 2: CircleCI + publicación en Docker Hub
├── docker-compose.yml
├── .env.example             # Plantilla de variables (sin secretos)
├── CHANGELOG.md             # Historial de versiones (SemVer)
└── README.md
```

## Requisitos

- Docker Engine 24+ y Docker Compose v2 (`docker compose`)
- Puerto **5000** libre en el host (configurable con `BACKEND_PORT` en `.env`)

## Levantar los contenedores

```bash
# 1. Clonar
git clone https://github.com/wrafael91/Freelancer-App.git
cd Freelancer-App

# 2. Crear el archivo de variables y cambiar las claves
cp .env.example .env

# 3. Construir y levantar
docker compose up -d --build

# 4. Verificar estado (ambos deben quedar "healthy")
docker compose ps
```

> Si la contraseña de Mongo tiene caracteres especiales (`@ : / ? #`), codifícalos en URL
> o usa solo letras y números, porque va dentro de `MONGODB_URI`.

## Probar la comunicación (ida y vuelta)

```bash
bash scripts/prueba-comunicacion.sh
```

El script:
1. Resuelve `mongo` por DNS desde dentro del contenedor `backend`.
2. Llama a `GET /api/health`, que hace ping a Mongo e informa el host usado (`mongo`).
3. **Escribe** un usuario con `POST /api/auth/register`.
4. **Lee** ese mismo usuario con `GET /api/auth/user`.
5. Confirma el documento directamente en el contenedor `mongo` con `mongosh`.

Prueba manual equivalente:

```bash
curl http://localhost:5000/api/health

curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Ana","email":"ana@test.com","password":"secreto123"}'
# -> {"token":"..."}

curl http://localhost:5000/api/auth/user -H "Authorization: Bearer <token>"
```

## Comandos útiles (evidencias)

```bash
docker build -t freelancer-app-backend:1.2.0 ./backend   # construir solo la imagen
docker compose ps                                         # estado de servicios
docker network inspect freelancer-net                     # contenedores en la red propia
docker compose logs -f backend                            # logs del backend
docker compose down                                       # apagar (conserva datos)
docker compose down -v                                    # apagar y borrar el volumen
```

## Integración continua

El mismo cambio en GitHub dispara tres herramientas que construyen las dos imágenes,
levantan el compose y ejecutan `scripts/prueba-comunicacion.sh`. Si la prueba falla, las tres marcan el build en rojo.

```mermaid
flowchart LR
    D[Commit local] -- git push --> G[GitHub<br/>wrafael91/Freelancer-App]
    G -- evento push / PR --> A[GitHub Actions<br/>build + prueba]
    G -- webhook --> C[CircleCI<br/>build + prueba]
    C -- main o vX.Y.Z --> H[(Docker Hub<br/>freelancer-app-backend)]
    J[Jenkins local<br/>Poll SCM ~2 min] -- consulta --> G
    J --> JB[Checkout, Build y Test]
```

| Herramienta | Dónde corre | Disparo | Archivo | Publica imagen |
|---|---|---|---|---|
| Jenkins | Contenedor local (Docker Desktop) | Poll SCM cada ~2 min | `Jenkinsfile` | No (etiqueta local `build-N` y `sha-xxxxxxx`) |
| GitHub Actions | Nube (runner `ubuntu-latest`) | Push, pull request, etiqueta o manual | `.github/workflows/docker-ci.yml` | No |
| CircleCI | Nube (VM `ubuntu-2404`, clase medium) | Push y etiquetas `vX.Y.Z` | `.circleci/config.yml` | Sí, en Docker Hub (solo `main` y etiquetas) |

Imagen publicada: [`wrmp25/freelancer-app-backend`](https://hub.docker.com/r/wrmp25/freelancer-app-backend/tags)
con las etiquetas `sha-<commit>`, `latest` (rama `main`) y `1.2.0` (etiqueta `v1.2.0`).

### Jenkins (Entrega 2)

```mermaid
flowchart LR
    D[Commit local] -- git push --> G[GitHub<br/>main]
    J[Jenkins<br/>Poll SCM cada ~2 min] -- detecta cambio --> G
    J --> C[Checkout] --> B["Build<br/>.env desde credenciales<br/>build backend + mongo"] --> T["Test<br/>compose up --wait<br/>prueba-comunicacion.sh"]
    T --> P{"post"}
    P -- éxito / fallo --> L[Historial y consola]
    P -- cleanup --> X[compose down -v<br/>borra .env]
```

- `jenkins/` contiene el `Dockerfile` (base `jenkins/jenkins:lts` + cliente de Docker y Compose),
  la lista de plugins y el compose que levanta Jenkins con el volumen `jenkins_home`
  y el socket de Docker montado.
- `Jenkinsfile` define el pipeline como código con las etapas **Checkout**, **Build** y **Test**
  y un bloque `post`. Los secretos (`MONGO_USER`, `MONGO_PASSWORD`, `JWT_SECRET`) son
  credenciales de Jenkins; el `.env` se genera en cada build y se borra al terminar.
- El disparo es por **Poll SCM**: Jenkins corre en `localhost`, así que GitHub no puede
  llamar a un webhook; Jenkins consulta el repositorio cada ~2 minutos.

```bash
docker compose down                                   # apaga el stack de desarrollo (usa los mismos nombres)
docker compose -f jenkins/docker-compose.yml up -d --build
# Contraseña inicial (en PowerShell; en Git Bash anteponer MSYS_NO_PATHCONV=1)
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

### GitHub Actions (servicio en la nube 1, en lugar de Travis CI)

`.github/workflows/docker-ci.yml` se ejecuta en cada `push`, `pull request` y etiqueta `vX.Y.Z`
(y a mano desde la pestaña *Actions*): genera un `.env` temporal con claves aleatorias,
construye las dos imágenes, levanta el compose esperando que ambos servicios estén `healthy`
y ejecuta la prueba de comunicación. Si algo falla, el check queda en rojo y se muestran los logs.
El resultado de la prueba se guarda como artefacto del run.

### CircleCI (servicio en la nube 2, en lugar de Codeship)

`.circleci/config.yml` define el workflow `ci` con dos jobs:

1. **build-and-test**: el mismo flujo de construcción y prueba, en una máquina virtual Linux
   (`machine executor`), porque la prueba usa `localhost:5000` y `docker compose exec`.
2. **publish-backend**: solo en `main` y en etiquetas `vX.Y.Z`, y solo si el job anterior pasó.
   Construye la imagen del backend y la publica en Docker Hub.

Las credenciales `DOCKERHUB_USERNAME` y `DOCKERHUB_TOKEN` (access token, no la contraseña)
viven en el contexto `dockerhub` de CircleCI.

## Versiones

Se usa [versionado semántico](https://semver.org/lang/es/). Cada entrega tiene su etiqueta en GitHub
y sus cambios están en [CHANGELOG.md](CHANGELOG.md).

## Variables de entorno

| Variable | Uso |
|---|---|
| `MONGO_USER` / `MONGO_PASSWORD` | Usuario root de Mongo (crea el contenedor 2 y los usa el 1) |
| `MONGO_DB` | Base de datos de la aplicación |
| `JWT_SECRET` | Firma de tokens del backend |
| `BACKEND_PORT` | Puerto del host para la API (por defecto 5000) |
| `FRONTEND_URL` | Origen permitido por CORS |
