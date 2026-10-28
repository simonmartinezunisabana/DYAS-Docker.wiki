# Caché de capas

Cada instrucción del Dockerfile que modifica archivos (`COPY`, `RUN`) genera una **capa**. Docker reutiliza (`CACHED`) las capas que no cambiaron, **siempre que ninguna capa anterior haya cambiado**. Por eso el orden de las instrucciones determina cuánto trabajo se repite en cada *build*.

## Experimento

Se cambió el código (`app.py`) y se midió el tiempo de reconstrucción con `Measure-Command` en dos versiones del Dockerfile:

- **Orden correcto** (el Dockerfile real): `COPY requirements.txt` → `RUN pip install` → `COPY . .`
- **Orden alternativo** (`Dockerfile.bad`, solo para la prueba): `COPY . .` → `RUN pip install`

```dockerfile
# Dockerfile.bad: COPY . . ANTES de instalar las dependencias
FROM python:3.14-slim
WORKDIR /app
COPY . .
RUN pip install --no-cache-dir -r requirements.txt
RUN useradd --system --no-create-home app
USER app
ENV NAME=World
EXPOSE 8000
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "app:app"]
```

## Resultados

Ambas pruebas se hicieron con el mismo cambio en `app.py`:

| Orden del Dockerfile | Paso `pip install` | Tiempo total |
|---|---|---|
| `COPY . .` **antes** de `pip install` | Se ejecuta de nuevo (7.6 s: descarga e instala las 9 dependencias) | **9.84 s** |
| `requirements.txt` primero (Dockerfile real) | `CACHED` | **1.24 s** |

Con el orden correcto la reconstrucción fue unas **8 veces más rápida**.

### Orden correcto: `pip install` en `CACHED` (1.24 s)

Las capas `WORKDIR`, `COPY requirements.txt` y `RUN pip install` aparecen como `CACHED`. Solo se rehacen `COPY . .` y la creación del usuario:

![Build con la capa de dependencias en CACHED](/simonmartinezunisabana/DYAS-Docker/wiki/Imagenes/03-cache-correcto.png)

### Orden alternativo: las dependencias se reinstalan (9.84 s)

Al estar `COPY . .` antes, cualquier cambio en `app.py` invalida esa capa y **todas las siguientes**, incluida la instalación de dependencias:

![Build con el orden alternativo: 9.84 s](/simonmartinezunisabana/DYAS-Docker/wiki/Imagenes/04-cache-incorrecto.png)

## Conclusión

Responde la pregunta de discusión del taller: si `COPY . .` estuviera antes de `RUN pip install`, **cada cambio de código reinstalaría todas las dependencias**. Aquí son solo 3 paquetes directos (9 en total con sus dependencias) y la diferencia ya es de varios segundos; en un proyecto con muchas dependencias (por ejemplo `npm install` o `mvn dependency:go-offline`) pasaría de segundos a minutos en cada *build*. La regla es poner primero lo que cambia poco y al final lo que cambia mucho.

El `Dockerfile.bad` se eliminó después de la prueba para no dejar archivos innecesarios en el repositorio.
