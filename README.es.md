<p align="right"><a href="README.md">English</a></p>

# File Metadata Inspector

Aplicación para leer y editar metadatos técnicos. El formulario recibe un archivo, presenta sus propiedades y permite descargar una copia editada en los formatos compatibles.

## Analizar un archivo de ejemplo

### 1. Seleccionar un archivo de texto

Usé un archivo UTF-8 de 48 bytes llamado `demo.txt` con dos líneas de contenido ficticio. Abre el selector y elige un archivo propio.

![Selector de archivos antes del análisis](docs/select.png)

### 2. Comparar el resultado con el original

El resultado muestra `demo.txt`, `48 Bytes`, `text/plain` y `.txt`. Compara el tamaño en bytes con el original. Los acentos y los saltos de línea pueden cambiarlo. Hice este paso sin cuenta. El historial de cuenta quedó fuera de la prueba.

![Tarjetas de resultados de demo.txt](docs/result.png)

## Escribir metadatos en una copia PNG

### 1. Revisar el original

Elige un PNG propio y pulsa **Extraer metadata**. El patrón que usé se llama `patron.png`. Es una imagen RGB de 8 bits por canal, 320 × 180 píxeles y 2694 bytes. Los valores de tu archivo serán distintos.

![Análisis del patrón PNG con sus dimensiones, tipo y tamaño](docs/png-analysis.png)

### 2. Descargar y comprobar la copia

Completa **Título**, **Autor**, **Descripción** y **Comentario**. Pulsa **Descargar archivo actualizado**. Con ExifTool 13.69 instalado en el servidor, el navegador recibió `patron.metadata.png` (2943 bytes). El editor respondió con HTTP 200, `image/png` y `Cache-Control: no-store`.

![Los cuatro campos de ejemplo en el editor y el botón de descarga](docs/png-edit.png)

Abre la descarga con un lector de metadatos. Si usas ExifTool, puedes ejecutar esta consulta en la carpeta de descargas.

```sh
exiftool -Title -Author -Description -Comment -ImageWidth -ImageHeight patron.metadata.png
```

Los cuatro campos coincidieron con la captura. Al comparar los valores RGB comprobé que los 57 600 píxeles seguían iguales. El original conservó su SHA-256 y la carpeta temporal de edición del servidor quedó vacía tras la descarga.

### Si el editor no está disponible

Al repetir la prueba sin el ejecutable, el análisis siguió funcionando. El editor respondió con HTTP 503 y el navegador no descargó ningún archivo. Revisa la instalación de ExifTool en el servidor o la ruta del ejecutable en `METADATA_EXIFTOOL_BIN` antes de volver a intentarlo.

![El aviso en rojo bajo los botones indica que el editor no está disponible en el servidor](docs/editor-unavailable.png)

## Funciones

- El navegador y el servidor validan el tamaño. El límite predeterminado es 1 GiB (1.073.741.824 bytes). El servidor permite configurarlo con `METADATA_MAX_FILE_BYTES`.
- Lectura por flujo de datos, detección del tipo, extensión, tamaño y fecha de análisis.
- Edición de campos compatibles como título, autor, descripción, derechos, palabras clave y comentarios.
- Descarga directa desde una copia temporal, sin enlaces públicos ni alojamiento permanente.
- Cuentas opcionales con cookies `HttpOnly`, consulta de dispositivos y revocación de sesiones.
- Historial de análisis vinculado a la cuenta y diseño adaptable a móviles.

## Tecnología

El servidor HTTP de Node.js usa Busboy para leer el archivo y ExifTool para escribir campos compatibles. PostgreSQL guarda metadatos, sesiones y registros de usuario. El proyecto emplea PBKDF2 para las contraseñas, HTML, CSS y JavaScript para la interfaz y Anime.js para las transiciones. Incluye ejemplos de Apache y systemd.

## Privacidad

El análisis lee el archivo por partes y mantiene una muestra en memoria. Para editar, el servidor escribe una copia temporal y solicita que se elimine la carpeta de trabajo al terminar. La base de datos guarda registros de análisis y también puede contener cuentas, sesiones, eventos, detalles de solicitudes y bloqueos administrativos.

Revisa los campos antes de compartir cualquier copia. Los ejemplos de configuración usan marcadores. Mantén los valores privados y los archivos de entorno fuera de Git.

## Alcance

Este proyecto muestra el diseño de la interfaz, la validación y el tratamiento de archivos. Los detalles del despliegue privado se mantienen separados.
