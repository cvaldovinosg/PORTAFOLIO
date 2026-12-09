# Portafolio digital · Constanza Valdovinos

Sitio estático (HTML, CSS y JS en `index.html`; videos e imágenes en `media/`).

## Publicar en GitHub Pages
1. Crea un repositorio nuevo en GitHub (por ejemplo `portafolio`).
2. Sube el contenido de esta carpeta a la raíz del repositorio (`index.html`, `media/`, `.nojekyll`).
3. En el repositorio: Settings > Pages > Source: "Deploy from a branch", rama `main`, carpeta `/ (root)`.
4. En uno o dos minutos queda en `https://TU-USUARIO.github.io/portafolio/`.

## Reemplazar imágenes de muestra
En `index.html`, al inicio del script, el objeto `IMG` acepta rutas por id. Ejemplos:
`"marcha-1":"media/marcha1.jpg"`, `"retrato":"media/retrato.jpg"`, `"soul-1":"media/soul1.jpg"`, `"soul-cover":"media/soul-portada.jpg"`.
