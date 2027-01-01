<p align="right"><a href="README.es.md">Español</a></p>

# File Metadata Inspector

What changes when you edit image metadata? I tested analysis with a text file and editing with a sample PNG. I checked the written fields, the pixels and the original file separately.

## Inspect a sample file

### 1. Select a local text file

I used a 48-byte UTF-8 text file named `demo.txt` with two lines of fictional content. Open the upload area and choose a file you own.

![File selector before analysis](docs/select.png)

### 2. Compare the result with the source

The result shows `demo.txt`, `48 Bytes`, `text/plain` and `.txt`. Compare the byte count with the original. Accents and line endings can change it. This step used the guest workflow. Account history was outside the test.

![The result cards for demo.txt](docs/result.png)

## Write metadata to a PNG copy

### 1. Inspect the source

Choose a PNG you own and select **Extraer metadata**. The Spanish interface shows the file properties. My test pattern was `patron.png`, an RGB image with 8 bits per channel, 320 × 180 pixels and 2,694 bytes. Your file will have different values.

![Analysis of the sample PNG with its dimensions, file type and size](docs/png-analysis.png)

### 2. Save and check the copy

Fill in **Título**, **Autor**, **Descripción** and **Comentario**. Select **Descargar archivo actualizado**. With ExifTool 13.69 installed on the server, the browser received `patron.metadata.png` (2,943 bytes). The editor returned HTTP 200 with `image/png` and `Cache-Control: no-store`.

![Four sample fields entered in the metadata editor and the download action](docs/png-edit.png)

Open the downloaded file with a metadata reader. With ExifTool you can run the following check from the download folder.

```sh
exiftool -Title -Author -Description -Comment -ImageWidth -ImageHeight patron.metadata.png
```

The four fields matched the entries in the screenshot. A separate RGB comparison found all 57,600 pixels unchanged. The original kept its SHA-256 digest and the server's temporary editing directory was empty after the download.

### If editing is unavailable

With the executable missing, analysis still worked. The editor returned HTTP 503 and the browser received no file. Check the server's ExifTool installation or the executable path in `METADATA_EXIFTOOL_BIN` before trying again.

![The red message under the buttons says the editor is unavailable on this server](docs/editor-unavailable.png)

## What changed in the test

| File or test | What I verified |
| --- | --- |
| `demo.txt` | 48 bytes, identified as `text/plain`. |
| `patron.png` | 2,694 bytes, 320 × 180 pixels and the same SHA-256 digest after editing the copy. |
| `patron.metadata.png` | 2,943 bytes, four verified fields and all 57,600 RGB pixels unchanged. |
| Without ExifTool | Analysis worked. Editing returned HTTP 503 and downloaded no copy. |

The copy grew by **249 bytes**. To check whether the image itself had changed, I compared the RGB values after decoding both files. File size alone could not answer that question.

## Features

- The browser and server check file size. The default limit is 1 GiB (1,073,741,824 bytes). Set `METADATA_MAX_FILE_BYTES` to change it.
- Analysis reports the name, extension, MIME type, size, analysis date and any detectable format-specific properties.
- Depending on the format, you can edit fields such as title, author, description, copyright, keywords and comments. You download the copy directly without a public link.
- Optional accounts add analysis history, active device review and session revocation. The interface adapts to mobile screens.

## Technology

The [HTTP server](server.js) requires Node.js 22 or later. It uses Busboy for streaming uploads and ExifTool to write supported fields. The [PostgreSQL schema](sql/schema.sql) stores analysis and account records. The application uses PBKDF2 for passwords and `HttpOnly` cookies for sessions.

The [interface](public/app.js) uses HTML, CSS, JavaScript and Anime.js. The repository includes templates for [Apache](deploy/008-metadata.conf) and [systemd](deploy/metadata.service). Adapt these to your environment before use.

## Privacy

Analysis keeps a sample in memory and discards it after processing. Editing writes a temporary copy on the server and requests removal of the working directory when finished. The database can also hold accounts, sessions, events, request details and administrative blocks.

Review the metadata before sharing a copy. The configuration examples use placeholders. Keep private values and environment files out of Git.

## Scope

I used my own test files and sample data to check selection, validation and download behavior. The tests did not cover user accounts or the private deployment.
