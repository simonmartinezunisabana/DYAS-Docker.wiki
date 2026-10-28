# Publicación en un registro

Para compartir una imagen se usa un **registro**. En este taller se publicó la imagen en **Docker Hub**.

**Imagen publicada:** https://hub.docker.com/r/simonmartinez/friendlyhello

## Comandos

El nombre de la imagen es `usuario/repositorio`; el usuario es el *namespace* obligatorio. Se publicó con una etiqueta de versión y con `latest`:

```powershell
docker login -u simonmartinez        # con un Personal Access Token, no la contraseña
docker build -t simonmartinez/friendlyhello:0.1.0 -t simonmartinez/friendlyhello:latest .
docker push simonmartinez/friendlyhello:0.1.0
docker push simonmartinez/friendlyhello:latest
```

El segundo `push` reportó `Layer already exists` en todas las capas y ambos terminaron con el mismo *digest*: `0.1.0` y `latest` son **la misma imagen** con dos etiquetas. En la siguiente versión se subiría `0.2.0` y `latest` pasaría a apuntar a ella, mientras `0.1.0` seguiría disponible.

La pestaña **Tags** del repositorio muestra las dos etiquetas:

![Docker Hub: etiquetas 0.1.0 y latest](/simonmartinezunisabana/DYAS-Docker/wiki/Imagenes/10-dockerhub.png)

## Ejercicios

### Ejercicio 1: usar mi imagen publicada

`friendlyhello/docker-compose.hub.yaml` es el Compose de la [Parte 2](Docker-Compose) pero con `image: simonmartinez/friendlyhello:0.1.0` en lugar de `build: .`. Para comprobar que la imagen se descarga realmente del registro y no de la caché local, primero se eliminaron las copias locales (`docker rmi`). La salida muestra `Pulled`:

![Ejercicio 1: la imagen propia se descarga de Docker Hub](/simonmartinezunisabana/DYAS-Docker/wiki/Imagenes/11-ejercicios1.png)

### Ejercicio 2: usar la imagen de una compañera

`friendlyhello/docker-compose.companero.yaml` usa `image: amyjean/friendlyhello:latest`, publicada por una compañera. También se descargó del registro (`Pulled`), `redis` quedó `Healthy` y `web` arrancó:

![Ejercicio 2: imagen de una compañera descargada de Docker Hub](/simonmartinezunisabana/DYAS-Docker/wiki/Imagenes/11-ejercicios2.png)

Los dos ejercicios se resolvieron en archivos de Compose separados para conservar intacto el `docker-compose.yaml` del Paso 5.

## Nota sobre GitHub Container Registry

El procedimiento en GHCR es el mismo (`docker login ghcr.io`, `docker tag` con el prefijo `ghcr.io/<usuario>/` y `docker push`); cambian el nombre de la imagen y la credencial. En este taller se usó Docker Hub.
