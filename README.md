# catalogodeanforas.cl

Catálogo de ánforas para mascotas (sin precios). Un solo `index.html` + fotos en `img/`.

## Publicación
Cada vez que se sube un cambio a `main`, GitHub Actions (`.github/workflows/publicar.yml`) sube `index.html` e `img/` por FTP a `public_html`.
Necesita los secretos `FTP_SERVER`, `FTP_USERNAME` y `FTP_PASSWORD` en Settings → Secrets and variables → Actions.

Enlace personalizado para clínicas: `https://catalogodeanforas.cl/?de=Nombre%20Clínica&wa=56912345678`
