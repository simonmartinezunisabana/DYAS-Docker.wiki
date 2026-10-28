# Balanceo de carga con Traefik

Se ejecutan **5 réplicas** del servicio `web` detrás de **Traefik**, un balanceador de carga que reparte las peticiones entre ellas.

## `docker-compose.traefik.yaml`

```yaml
services:
  web:
    build: .
    depends_on:
      redis:
        condition: service_healthy
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.web.rule=Host(`localhost`)"
      - "traefik.http.routers.web.entrypoints=web"
      - "traefik.http.services.web.loadbalancer.server.port=8000"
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
  traefik:
    image: traefik:v3.7
    command:
      - "--api.insecure=true"
      - "--providers.docker=true"
      - "--providers.docker.exposedByDefault=false"
      - "--entrypoints.web.address=:4000"
    ports:
      - "4000:4000"   # aplicacion, a traves del balanceador
      - "8080:8080"   # dashboard de Traefik (solo para pruebas locales)
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock:ro"
```

Diferencias respecto al Compose anterior:

- `web` **ya no publica puertos**: solo Traefik recibe tráfico desde fuera (puerto 4000).
- Traefik lee las **etiquetas** (`labels`) de los contenedores para saber a cuáles enviar tráfico, en qué puerto escuchan y con qué regla (`Host(localhost)`).
- Traefik solo envía tráfico a réplicas `healthy`, por eso es importante el `HEALTHCHECK` del Dockerfile.

## Ejecución con 5 réplicas

```powershell
docker compose -f docker-compose.traefik.yaml up -d --build --scale web=5
docker compose -f docker-compose.traefik.yaml ps
```

Las 5 réplicas de `web` (`friendlyhello-web-1` a `-5`) están `healthy`, junto con Redis y Traefik:

![5 réplicas de web healthy, redis y traefik](/simonmartinezunisabana/DYAS-Docker/wiki/Imagenes/07-traefik-ps.png)

## Hostnames distintos

Se hicieron 10 peticiones a http://localhost:4000 con un bucle de PowerShell. Cada petición la atiende una réplica distinta (el *hostname* es el identificador del contenedor), y el contador sigue aumentando de forma continua porque todas comparten el mismo Redis:

| Petición | Hostname | Visitas |
|---|---|---|
| 1 | `d25fa64f6744` | 10 |
| 2 | `8efcdd9f903c` | 11 |
| 3 | `4c73c4ae7265` | 12 |
| 4 | `2295586b03a9` | 13 |
| 5 | `e6bd5dc28ce8` | 14 |
| 6 | `2295586b03a9` | 15 |
| 7 | `e6bd5dc28ce8` | 16 |
| 8 | `8efcdd9f903c` | 17 |
| 9 | `d25fa64f6744` | 18 |
| 10 | `4c73c4ae7265` | 19 |

Aparecen **5 hostnames distintos** (uno por réplica):

![Bucle con 5 hostnames distintos y visitas del 10 al 19](/simonmartinezunisabana/DYAS-Docker/wiki/Imagenes/08-hostnames.png)

## Dashboard de Traefik

En http://localhost:8080, el servicio `web@docker` es de tipo `loadbalancer`, con estado *Success*, y lista los **5 servidores en `UP`** (las IP internas de las réplicas, puerto 8000). El router usa la regla `Host(localhost)`:

![Dashboard de Traefik con web@docker y 5 servidores UP](/simonmartinezunisabana/DYAS-Docker/wiki/Imagenes/09-dashboard.png)

## Alcance de la demostración

Las 5 réplicas corren en la **misma máquina**: si esa máquina falla, fallan todas, así que esto reparte carga pero no da alta disponibilidad (ver la [Reflexión final](Reflexion-final)). Además, `--api.insecure=true` deja el dashboard sin autenticación y montar `docker.sock` le da a Traefik control sobre Docker. Ambas cosas solo son aceptables en un entorno local de pruebas.

Se usa `localhost` y no `127.0.0.1` porque la regla del router es `Host(localhost)`.
