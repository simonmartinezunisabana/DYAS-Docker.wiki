# Dockerfile del proyecto

La Parte 4 se aplica al **proyecto del equipo: AsisTec**, el sistema de solicitud de soporte técnico para aulas (Corte 2). Repositorio: https://github.com/simonmartinezunisabana/soporte-tecnico-corte2

> **Adaptación al stack.** El README del taller usa una aplicación Java/Spring Boot con Maven como ejemplo. El backend de AsisTec es **Node.js** (Express, Socket.IO y SQLite mediante `node:sqlite`, con arquitectura hexagonal), así que el Dockerfile *multi-stage* aplica los mismos principios con las herramientas de Node: una etapa instala solo las dependencias de producción y la imagen final contiene únicamente el runtime, esas dependencias y el código.

Archivos del proyecto relacionados con Docker:

| Archivo | Función |
|---|---|
| `backend/Dockerfile` | Imagen *multi-stage* del backend |
| `backend/.dockerignore` | Deja fuera del *build context* tests, scripts, `.env`, etc. |
| `docker-compose.yml` | Levanta el backend con su base de datos SQLite en un volumen |
| `.env.example` | Variables necesarias con valores de ejemplo (el `.env` real está en `.gitignore`) |

## `backend/Dockerfile`

```dockerfile
# syntax=docker/dockerfile:1

# Etapa 1: instalar SOLO las dependencias de produccion
# (sin jest, eslint, supertest, playwright... que no deben llegar a la imagen final)
FROM node:22.22-bookworm-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev

# Etapa 2: imagen final, solo con el runtime, las dependencias y el codigo
FROM node:22.22-bookworm-slim
ENV NODE_ENV=production \
    PORT=3000 \
    DB_PATH=/data/soporte.db
WORKDIR /app

# Carpeta de la base SQLite, con dueno no privilegiado.
RUN mkdir /data && chown node:node /data

COPY --from=deps --chown=node:node /app/node_modules ./node_modules
COPY --chown=node:node package.json ./
COPY --chown=node:node src ./src

# La imagen oficial de Node ya trae el usuario "node" (sin privilegios)
USER node
EXPOSE 3000

# Disponible si responde HTTP (GET /api/salud debe responder 200).
# La imagen slim no trae curl, por eso se usa el propio Node.
HEALTHCHECK --interval=10s --timeout=3s --start-period=20s --retries=5 \
  CMD node -e "require('http').get('http://127.0.0.1:3000/api/salud',r=>process.exit(r.statusCode===200?0:1)).on('error',()=>process.exit(1))"

# Se ejecuta node directo (no "npm start") para que las senales de Docker
# lleguen al proceso y el contenedor se apague limpio.
CMD ["node", "--disable-warning=ExperimentalWarning", "src/server.js"]
```

(Se omitieron algunos comentarios del archivo original; el contenido ejecutable es el mismo.)

## Qué hace cada parte

| Elemento | Explicación |
|---|---|
| `FROM node:22.22-bookworm-slim AS deps` | Primera etapa con versión fija de la imagen base. Node 22 se necesita porque el backend usa el módulo `node:sqlite` (`engines: >=22.13`) y así no hay que compilar nada nativo |
| `npm ci --omit=dev` | Instala exactamente lo del `package-lock.json` y **sin** las dependencias de desarrollo (jest, eslint, supertest, playwright) |
| `COPY package*.json` antes de `COPY src` | Las dependencias quedan en una capa que se reutiliza mientras no cambien (la misma idea de la [caché de capas](Cache-de-capas)) |
| `--mount=type=cache,target=/root/.npm` | Caché de BuildKit para las descargas de npm entre *builds* |
| Segunda etapa + `COPY --from=deps` | La imagen final solo copia `node_modules` de producción y el código: no arrastra la etapa de instalación |
| `USER node` | La imagen oficial de Node trae el usuario `node` sin privilegios; el proceso no corre como `root` |
| `mkdir /data && chown node:node /data` | La carpeta de la base SQLite pertenece al usuario sin privilegios. El volumen de Compose hereda esos permisos |
| `HEALTHCHECK` sobre `/api/salud` | Endpoint propio que responde `{"estado":"ok"}` y no depende de servicios externos. Usa el propio Node porque la imagen *slim* no trae `curl` |
| `CMD ["node", ...]` | Ejecuta `node` directamente (no `npm start`) para que las señales de Docker lleguen al proceso y el contenedor se apague limpio |

## `.dockerignore` (`backend/`)

```text
node_modules/
data/
tests/
coverage/
scripts/
.git/
.github/
.idea/
.vscode/
*.md
.env
.env.*
Dockerfile
.dockerignore
eslint.config.js
jest*.config.js
```

Deja fuera las dependencias locales, las pruebas, los scripts de evidencia y, sobre todo, `.env` y `.env.*`, para que las claves locales nunca terminen dentro de la imagen.

## Docker Compose y variables de entorno

```yaml
name: asistec

services:
  backend:
    build: ./backend
    image: asistec-backend:dev
    ports:
      - "3000:3000"
    environment:
      PORT: "3000"
      DB_PATH: /data/soporte.db
      # Obligatoria: sin ella Compose se detiene en lugar de arrancar con un secreto vacio
      JWT_SECRET: ${JWT_SECRET:?Defina JWT_SECRET (ver .env.example)}
      MINUTOS_SIN_RESPUESTA: ${MINUTOS_SIN_RESPUESTA:-5}
      MINUTOS_EN_COLA: ${MINUTOS_EN_COLA:-10}
      INTERVALO_ESCALACION_MS: ${INTERVALO_ESCALACION_MS:-30000}
    volumes:
      - datos-soporte:/data
    restart: unless-stopped

volumes:
  datos-soporte:
```

- `${JWT_SECRET:?mensaje}` es una variable **obligatoria**: si falta, Compose se detiene en lugar de arrancar con un secreto vacío. Las demás tienen valor por defecto (`:-`).
- La base de datos es SQLite, un archivo (`/data/soporte.db`) que vive en el volumen nombrado `datos-soporte`, así que **no hay un servicio de base de datos aparte** y los datos sobreviven a `docker compose down`.
- El secreto no está en el código ni en la imagen: se lee del `.env`, que está en `.gitignore`. El repositorio solo incluye `.env.example`.

## Verificación

Se ejecutó, desde la raíz del proyecto: `docker build --check ./backend`, `docker compose up -d --build`, `docker compose ps` y las comprobaciones siguientes.

**1. `docker build --check ./backend`:** `Check complete, no warnings found.`

**2. Aplicación funcionando y `healthy`.** `docker compose ps` muestra `asistec-backend-1` en estado `healthy` (se ve tras 16 minutos de ejecución) y `curl http://localhost:3000/api/salud` responde `{"estado":"ok"}`:

![AsisTec en un contenedor: healthy y /api/salud responde ok](/simonmartinezunisabana/DYAS-Docker/wiki/Imagenes/12-proyecto.png)

**3. Usuario sin privilegios:**

```text
> docker compose exec backend id
uid=1000(node) gid=1000(node) groups=1000(node)
```

**4. El *multi-stage* funciona: las herramientas de desarrollo no llegan a la imagen:**

```text
> docker compose exec backend sh -c "test -d node_modules/jest && echo 'jest SI esta' || echo 'jest NO esta en la imagen'"
jest NO esta en la imagen
```

**5. Tamaño:** `docker images asistec-backend:dev` reporta **82.1 MB** de contenido (tamaño comprimido) y 343 MB de uso en disco una vez descomprimida.

## Cumplimiento del checklist del proyecto

- [x] Dockerfile *multi-stage* con imagen base de versión fija y usuario sin privilegios.
- [x] `.dockerignore` en el repositorio.
- [x] `docker-compose.yml` que deja el sistema funcionando con `docker compose up`.
- [x] Configuración por variables de entorno y `.env.example`, sin secretos en el código ni en la imagen.
- [x] *Healthcheck* definido en el Dockerfile y usado por Docker y Compose.
- [ ] Imagen construida en el pipeline de CI (pendiente: no se pide en la rúbrica de este taller).
- [ ] Escaneo con Trivy (opcional en el taller).
