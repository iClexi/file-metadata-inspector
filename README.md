<p align="right"><a href="README.es.md">Español</a></p>

# File Metadata Inspector

![Node.js](https://img.shields.io/badge/Node.js-22-0b6bcb?style=for-the-badge&logo=node.js&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-12365f?style=for-the-badge&logo=postgresql&logoColor=white)
![Default file size](https://img.shields.io/badge/File%20size-1%20GiB%20default-111827?style=for-the-badge)
![Portfolio](https://img.shields.io/badge/Portfolio-Demo-1877f2?style=for-the-badge)

File Metadata Inspector is a portfolio-focused web application for extracting and editing technical metadata from uploaded files. The interface is intentionally scoped to one task: receive a file, analyze safe technical details, optionally write common metadata fields, and present or return the result without acting as file storage.

This repository demonstrates UI design, upload validation, backend file handling, PostgreSQL persistence for analysis records, direct metadata-edit downloads, and careful handling of file metadata without turning the project into a file hosting or sharing platform.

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

## Highlights

- File-only metadata extraction flow.
- The browser and server check file size. The default limit is 1 GiB (1,073,741,824 bytes). The server can set a different limit with `METADATA_MAX_FILE_BYTES`.
- Analysis streams the input and keeps a sample in memory for type detection.
- Direct metadata editing for common fields such as title, author, description, copyright, keywords, and comment.
- Edited files are returned as direct downloads from a temporary server copy, without public links or permanent storage.
- Technical metadata view for file name, size, extension, MIME type, analysis date, and type-specific details when detectable.
- Optional account sessions with HttpOnly cookies, active-device review, and session revocation.
- No public download links, shared URLs, or file hosting behavior.
- PostgreSQL schema focused on metadata analysis records, user sessions, and account-owned analysis history, not stored file contents.
- Responsive dark blue interface with rounded panels, clear status states, and mobile-friendly layouts.

## Technology

- Node.js native HTTP server
- Busboy for streaming multipart file uploads
- ExifTool for writing supported metadata fields
- PostgreSQL for metadata analysis records
- PBKDF2 password hashing and database-backed session tokens
- Anime.js for focused interface motion and file-selection feedback
- HTML, CSS, and JavaScript frontend
- Apache reverse proxy and systemd deployment files included as sanitized examples

## Security Posture

Analysis discards the sampled content after processing. Editing writes a temporary copy on the server and requests removal of the working directory when finished. In addition to analysis records, the database can hold accounts, sessions, events, request details and administrative blocks.

Sensitive runtime values are intentionally omitted from the repository and should live in environment-specific secret stores.

Configuration examples use placeholders only. Real credentials, private IPs, internal URLs, API keys, authentication secrets, and `.env` files are not part of this project.

## Portfolio Note

This repository is presented as a professional development sample. It is meant to show implementation quality, design direction, validation, and secure file-handling decisions. Private deployment details and production-specific configuration have been omitted by design.
