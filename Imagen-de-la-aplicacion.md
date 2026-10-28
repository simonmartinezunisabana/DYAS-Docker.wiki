# Imagen de la aplicación

La aplicación `friendlyhello` es una página web en Flask que cuenta las visitas usando Redis. Se empaqueta en una imagen propia con buenas prácticas de construcción.

Archivos en `friendlyhello/`: `app.py`, `requirements.txt`, `.dockerignore` y `Dockerfile`.

## Dockerfile

```dockerfile
# Imagen base oficial de Python, con version fija
FROM python:3.14-slim

# Directorio de trabajo dentro de la imagen
WORKDIR /app

# Primero solo las dependencias: esta capa se reutiliza mientras requirements.txt no cambie
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Despues el codigo de la aplicacion
COPY . .

# Usuario sin privilegios para ejecutar la aplicacion
RUN useradd --system --no-create-home app
USER app

# Variable de entorno y puerto de la aplicacion
ENV NAME=World
EXPOSE 8000

# Docker marca el contenedor como "unhealthy" si la aplicacion deja de responder
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --start-interval=2s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health', timeout=2)"

# Servidor de produccion (gunicorn) en lugar del servidor de desarrollo de Flask
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "app:app"]
```

## Explicación de las directivas

| Directiva | Para qué sirve | Por qué importa |
|---|---|---|
| `FROM python:3.14-slim` | Imagen base con Python, variante *slim* | Versión fija: la imagen no cambia de un día para otro; *slim* reduce el tamaño |
| `WORKDIR /app` | Directorio de trabajo | Las instrucciones siguientes y el contenedor parten de `/app` |
| `COPY requirements.txt .` + `RUN pip install` | Instala las dependencias **antes** de copiar el código | Esa capa se reutiliza (`CACHED`) mientras `requirements.txt` no cambie. Ver [Caché de capas](Cache-de-capas) |
| `COPY . .` | Copia el código | Va después de las dependencias, porque cambia con más frecuencia |
| `USER app` | Ejecuta como usuario sin privilegios | Si la aplicación se compromete, el atacante no es `root` dentro del contenedor |
| `ENV NAME=World` | Variable de entorno | Se usa la forma `clave=valor` (la forma antigua genera `LegacyKeyValueFormat`) |
| `EXPOSE 8000` | Documenta el puerto | Un usuario sin privilegios no puede abrir puertos menores a 1024 |
| `HEALTHCHECK` | Docker consulta `/health` periódicamente | El endpoint no depende de Redis. Traefik solo envía tráfico a réplicas `healthy` |
| `CMD ["gunicorn", ...]` | Servidor de producción | El servidor de desarrollo de Flask no es para producción |

## `.dockerignore` y `requirements.txt`

`.dockerignore` evita que se envíen al *build context* (y por tanto que `COPY . .` copie a la imagen) los datos de Redis, los archivos de Compose y el repositorio:

```text
data/
docker-compose*.yaml
Dockerfile
.dockerignore
.git
__pycache__/
*.pyc
```

`requirements.txt` fija la versión de cada dependencia, para que la imagen se construya igual hoy y dentro de un año:

```text
Flask==3.1.3
redis==8.1.0
gunicorn==26.2.0
```

## Verificación

### `docker build --check` sin advertencias

Docker revisa el Dockerfile antes de construir. El resultado es `Check complete, no warnings found.`

![docker build --check sin advertencias](/simonmartinezunisabana/DYAS-Docker/wiki/Imagenes/01-build-check.png)

### Contenedor `healthy` y usuario sin privilegios

Se construyó con `docker build -t friendlyhello .` y se ejecutó con `docker run --rm -p 4000:8000 friendlyhello`. `docker ps` muestra el estado `(healthy)` y `docker exec <id> id` confirma que el proceso corre como el usuario `app` (uid 999) y no como `root`:

![docker ps con el contenedor healthy](/simonmartinezunisabana/DYAS-Docker/wiki/Imagenes/02-healthy-usuario1.png)

![docker exec id: uid=999(app)](/simonmartinezunisabana/DYAS-Docker/wiki/Imagenes/02-healthy-usuario2.png)

## Buenas prácticas aplicadas

- Versión fija de la imagen base y de las dependencias.
- Orden de capas: primero lo que cambia poco (dependencias), después el código.
- `.dockerignore` para un *build context* limpio.
- Usuario sin privilegios.
- `HEALTHCHECK` sobre un endpoint propio que no depende de servicios externos.
- Servidor de producción (gunicorn).
- Sin secretos en la imagen.
