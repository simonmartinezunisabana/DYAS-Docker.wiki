# Docker Compose

En lugar de levantar cada contenedor a mano, Compose describe la aplicación de varios servicios en un archivo YAML. Los servicios del mismo archivo comparten una red y se encuentran por su nombre: por eso `app.py` se conecta a Redis con `host="redis"`.

## `docker-compose.yaml`

```yaml
services:
  web:
    build: .
    ports:
      - "4000:8000"
    depends_on:
      redis:
        condition: service_healthy
  redis:
    image: redis:8.8
    command: redis-server --appendonly yes
    volumes:
      - ./data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
```

| Elemento | Explicación |
|---|---|
| `build: .` | `web` se construye con el Dockerfile de la carpeta; `redis` usa una imagen ya publicada (`image:`) con versión fija (`8.8`) |
| `ports: "4000:8000"` | Publica el puerto 8000 del contenedor en el 4000 del equipo |
| `healthcheck` de Redis | Ejecuta `redis-cli ping` cada 5 s para saber si Redis ya responde |
| `depends_on` con `condition: service_healthy` | `web` **no arranca hasta que Redis está `healthy`**. Un `depends_on` sin condición solo espera a que el contenedor *inicie*, no a que esté listo |
| `volumes: ./data:/data` + `--appendonly yes` | Redis guarda sus datos en la carpeta `data/` del equipo. Sobreviven aunque se elimine el contenedor |

## Evidencias

Se levantó con `docker compose up -d --build`. La salida muestra que Redis pasó a `Healthy` antes de que `web` empezara (`Started`), y `docker compose ps` muestra ambos servicios `healthy`:

![docker compose ps con redis y web healthy](/simonmartinezunisabana/DYAS-Docker/wiki/Imagenes/05-compose-ps.png)

### Contador de visitas funcionando

Al recargar http://localhost:4000 el contador aumenta, lo que demuestra que `web` y `redis` se comunican:

![Contador de visitas mayor a 1](/simonmartinezunisabana/DYAS-Docker/wiki/Imagenes/06-contador.png)

### Persistencia de los datos

Después de ejecutar `docker compose down` (que elimina los contenedores y la red) y volver a levantar con `docker compose up -d`, el contador **no se reinició**: continuó desde el valor anterior. Las pruebas posteriores con Traefik, que usan los mismos datos de `data/`, arrancaron en 10 visitas. Los datos viven en el volumen, no en el contenedor.

La carpeta `data/` está excluida del repositorio con `.gitignore`, y del *build context* con `.dockerignore`.
