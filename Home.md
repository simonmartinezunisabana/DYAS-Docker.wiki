# Taller de Docker

Documentación del **Taller de Docker** del curso *Diseño y Arquitectura de Software* (Ingeniería Informática, Universidad de La Sabana, Semestre 5).

## Integrante

| Nombre | Correo institucional |
|---|---|
| Simón Martínez | simonmaga@unisabana.edu.co |

El taller se desarrolló de forma individual.

## Propósito

Aprender a **crear imágenes propias, ejecutar contenedores y componer aplicaciones de varios servicios** con Docker y Docker Compose, aplicando buenas prácticas: versiones fijas, orden de capas (caché), `.dockerignore`, usuario sin privilegios, *healthcheck* y *multi-stage*. Al final se verifica lo aprendido sobre el proyecto del equipo (AsisTec).

## Contenido

| Página | Qué muestra |
|---|---|
| [Imagen de la aplicación](Imagen-de-la-aplicacion) | Dockerfile de `friendlyhello`, `docker build --check`, usuario sin privilegios y `healthy` |
| [Caché de capas](Cache-de-capas) | `CACHED` y comparación de tiempos con el orden alternativo |
| [Docker Compose](Docker-Compose) | Web + Redis, contador de visitas y `docker compose ps` |
| [Balanceo de carga](Balanceo-de-carga) | 5 réplicas detrás de Traefik, hostnames distintos y dashboard |
| [Registro](Registro) | Imagen publicada en Docker Hub (`0.1.0` y `latest`) y ejercicios |
| [Dockerfile del proyecto](Dockerfile-del-proyecto) | Dockerfile *multi-stage* del backend de AsisTec corriendo en un contenedor |
| [Reflexión final](Reflexion-final) | Respuestas a las preguntas del taller |

## Repositorios y enlaces

- Repositorio del taller: https://github.com/simonmartinezunisabana/DYAS-Docker
- Imagen en Docker Hub: https://hub.docker.com/r/simonmartinez/friendlyhello
- Repositorio del proyecto del equipo: https://github.com/simonmartinezunisabana/soporte-tecnico-corte2

## Estructura del repositorio

```text
hello-world/                      # Paso 1
 ├─ Dockerfile
 └─ hello
friendlyhello/                    # Pasos 2 a 6 y Parte 3
 ├─ app.py                        # aplicación web (Flask)
 ├─ requirements.txt              # dependencias con versión fija
 ├─ .dockerignore
 ├─ Dockerfile
 ├─ docker-compose.yaml           # web + redis
 ├─ docker-compose.traefik.yaml   # web (5 réplicas) + redis + traefik
 ├─ docker-compose.hub.yaml       # ejercicio 1: imagen propia desde Docker Hub
 └─ docker-compose.companero.yaml # ejercicio 2: imagen de una compañera
.gitignore                        # excluye data/ y .env
```

La carpeta `data/` (datos de Redis) la crea Compose y está excluida del repositorio con `.gitignore`.

## Entorno

Windows 11, Docker Desktop 4.90.0, Docker Engine 29.7.2 y Docker Compose v5.5.1.
