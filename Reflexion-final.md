# Reflexión final

## ¿Qué diferencia hay entre una imagen y un contenedor? ¿Y entre un volumen y la capa de escritura del contenedor?

Una **imagen** es una plantilla de solo lectura, hecha de capas: sistema base, dependencias, código y configuración. Un **contenedor** es una instancia en ejecución de esa imagen. De una misma imagen pueden salir muchos contenedores: en el [balanceo de carga](Balanceo-de-carga) levanté 5 contenedores `friendlyhello-web` a partir de la misma imagen `friendlyhello-web`, cada uno con su propio *hostname*. Crear o eliminar un contenedor no modifica la imagen.

Cuando un contenedor escribe archivos, lo hace en su **capa de escritura**, una capa delgada que se agrega encima de las capas de solo lectura de la imagen. Esa capa **desaparece con el contenedor**: `docker compose down` elimina los contenedores y con ellos todo lo que hayan escrito ahí. Un **volumen** (o un directorio montado, como `./data:/data`) vive fuera del contenedor y sobrevive a su eliminación. Lo comprobé con Redis: después de `docker compose down` y `up` el contador de visitas continuó donde iba, porque `./data` guarda los datos. Si Redis hubiera escrito en la capa del contenedor, el contador habría vuelto a cero. En el proyecto AsisTec ocurre lo mismo con la base SQLite: vive en `/data/soporte.db`, dentro del volumen `datos-soporte`, y no en el contenedor.

## ¿Por qué el orden de las instrucciones del Dockerfile afecta el tiempo de construcción?

Docker reutiliza (`CACHED`) una capa solo si ella y **todas las capas anteriores** no cambiaron. Si una capa cambia, se invalidan esa y todas las siguientes. Por eso conviene poner primero lo que cambia poco (dependencias) y al final lo que cambia mucho (el código).

Lo medí en el [experimento de caché](Cache-de-capas): al cambiar `app.py`, el Dockerfile con `requirements.txt` copiado primero tardó **1.24 s** (la instalación de dependencias salió `CACHED`), mientras que con `COPY . .` antes de `pip install` tardó **9.84 s**, porque cualquier cambio de código invalidaba la capa de la copia y obligaba a reinstalar todo. Con 3 paquetes la diferencia ya es notable; en un proyecto con muchas dependencias, repetido varias veces al día por todo un equipo y en el pipeline de CI, sería minutos perdidos. El Dockerfile del backend de AsisTec aplica el mismo criterio: copia `package.json` y `package-lock.json`, instala con `npm ci` y solo después copia `src`.

## ¿Por qué 5 réplicas en una sola máquina no dan alta disponibilidad?

Porque todas comparten los mismos puntos de falla. Las 5 réplicas corren sobre el mismo equipo, el mismo kernel, el mismo motor de Docker, el mismo disco y la misma red: si la máquina se apaga, si Docker se cae o si se queda sin memoria, fallan las 5 a la vez. Además, en mi montaje hay otros componentes únicos: una sola instancia de **Traefik** (si cae, nadie recibe tráfico, aunque las réplicas estén sanas) y una sola instancia de **Redis** (si cae, el contador deja de funcionar).

Lo que sí logra esta demostración es **repartir la carga** entre réplicas y tolerar que *un contenedor* falle: Traefik solo envía tráfico a las réplicas `healthy`. Para alta disponibilidad real hay que distribuir las réplicas en varios nodos con un orquestador (por ejemplo Kubernetes) y también replicar las capas de datos y de entrada. Esto también aplica a AsisTec: su base es un archivo SQLite en un volumen, que no se puede compartir entre varias réplicas del backend, así que escalarlo horizontalmente exigiría cambiar de base de datos.

## ¿Qué riesgos de seguridad tiene una imagen que corre como `root` o que incluye herramientas de compilación?

**Correr como `root`:** si alguien compromete la aplicación, obtiene `root` dentro del contenedor: puede instalar paquetes, modificar archivos del sistema y tiene más capacidades para intentar salir del contenedor, sobre todo si hay configuraciones débiles. Mi propio `docker-compose.traefik.yaml` monta `docker.sock` en Traefik, lo que le da control sobre Docker; con un proceso `root` comprometido, eso es muy peligroso, y por eso solo es aceptable en pruebas locales. Con un usuario sin privilegios (`app` en `friendlyhello`, `node` en AsisTec) el atacante queda con muchos menos permisos.

**Herramientas de compilación en la imagen final:** aumentan la **superficie de ataque** y el tamaño. Compiladores, gestores de paquetes y dependencias de desarrollo son software extra que puede tener vulnerabilidades conocidas (los escáneres como Trivy suelen reportarlas) y que le facilita a un atacante descargar, compilar o ejecutar herramientas. El *multi-stage* lo evita: en AsisTec comprobé que `jest` no está en la imagen final, que además pesa solo 82.1 MB comprimida (343 MB en disco), porque la etapa que instala dependencias queda fuera.

## Aprendizajes

- Una imagen reproducible depende de **versiones fijas** (base y dependencias) y de un *build context* limpio con `.dockerignore`.
- El `HEALTHCHECK` no es decorativo: Compose lo usa para ordenar el arranque (`depends_on` con `service_healthy`) y Traefik para decidir a qué réplicas enviar tráfico.
- Los datos que deben persistir van en volúmenes, y los secretos en variables de entorno (`.env` fuera del repositorio), nunca dentro de la imagen.
- El proyecto AsisTec ya cumplía estas prácticas; el taller me permitió **verificarlas con evidencia** (`--check`, usuario sin privilegios, `healthy`, ausencia de herramientas de desarrollo) en lugar de darlas por hechas.
- Siguientes pasos para el proyecto: construir la imagen en el pipeline de CI solo si pasan las pruebas, escanearla con Trivy y publicarla en un registro.
