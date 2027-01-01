<p align="right"><a href="README.md">English</a></p>

# File Metadata Inspector

¿Qué cambia al editar los metadatos de una imagen? Probé la lectura con un archivo de texto y la edición con un PNG de prueba. Comprobé por separado los campos escritos, los píxeles y el archivo original.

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

## Qué cambió en la prueba

| Archivo o prueba | Resultado que comprobé |
| --- | --- |
| `demo.txt` | 48 bytes y tipo `text/plain`. |
| `patron.png` | 2.694 bytes, 320 × 180 píxeles y el mismo SHA-256 después de editar la copia. |
| `patron.metadata.png` | 2.943 bytes, cuatro campos verificados y los mismos 57.600 píxeles RGB. |
| Sin ExifTool | El análisis funcionó. La edición devolvió HTTP 503 sin descargar una copia. |

El tamaño de la copia aumentó en **249 bytes**. Para comprobar si cambió la imagen comparé los valores RGB después de decodificar los dos archivos. Comparar solo los tamaños habría ocultado esa distinción.

## Funciones

- El navegador y el servidor validan el tamaño. El límite predeterminado es 1 GiB (1.073.741.824 bytes). Se configura con `METADATA_MAX_FILE_BYTES`.
- El análisis muestra el nombre, la extensión, el tipo MIME, el tamaño, la fecha de análisis y las propiedades que se puedan detectar.
- El editor admite campos como título, autor, descripción, derechos, palabras clave y comentarios según el formato. La copia se descarga directamente, sin un enlace público.
- Las cuentas opcionales permiten consultar el historial y los dispositivos activos y revocar sesiones. La interfaz se adapta a pantallas de móvil.

## Tecnología

El [servidor HTTP](server.js) requiere Node.js 22 o posterior. Usa Busboy para leer el archivo por partes y ExifTool para editar campos. El [esquema de PostgreSQL](sql/schema.sql) guarda los análisis y los registros de cuenta. El proyecto emplea PBKDF2 para las contraseñas y cookies `HttpOnly` para las sesiones.

La [interfaz](public/app.js) usa HTML, CSS, JavaScript y Anime.js. El repositorio incluye plantillas para [Apache](deploy/008-metadata.conf) y [systemd](deploy/metadata.service). Adáptalas al entorno antes de usarlas.

## Privacidad

El análisis mantiene una muestra en memoria y la descarta al terminar. Para editar, el servidor escribe una copia temporal y solicita la eliminación de su directorio de trabajo al finalizar. La base de datos también puede contener cuentas, sesiones, eventos, detalles de solicitudes y bloqueos administrativos.

Revisa los metadatos antes de compartir la copia. Los ejemplos de configuración usan marcadores. Mantén los valores privados y los archivos de entorno fuera de Git.

## Alcance

Las pruebas se hicieron con archivos propios y datos de ejemplo. Cubren la selección, la validación y la descarga. Quedaron fuera las cuentas de usuario y el despliegue privado.
