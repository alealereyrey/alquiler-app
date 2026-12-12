# Servicios CdLP — cáscara PWA

Esta carpeta es una página instalable (PWA) con icono completo que abre tu web app de Google Apps Script.

## Cómo publicarla (GitHub Pages, gratis)

1. Creá un repositorio nuevo en GitHub, por ejemplo `departamentos-app`.
2. Subí todo el contenido de esta carpeta a la raíz del repositorio
   (`index.html`, `manifest.json`, `sw.js` y la carpeta `icons/`).
3. En el repositorio: **Settings → Pages → Build and deployment → Deploy from a branch**,
   rama `main`, carpeta `/ (root)`. Guardá.
4. En unos minutos tu app queda en `https://TU-USUARIO.github.io/departamentos-app/`.

## Cómo instalarla en el Pixel

1. Abrí esa dirección en Chrome en el teléfono.
2. Menú **⋮ → Instalar aplicación** (si no aparece, esperá unos segundos y recargá).
3. Confirmá la instalación. Queda en tu pantalla principal con el icono completo, sin el logo de Chrome.
4. Borrá el acceso directo viejo de la carpeta «departamentos» y arrastrá la app nueva a la carpeta.

Al abrirla instalada, redirige sola a tu web app de Apps Script.
