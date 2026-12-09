# Portafolio digital · Constanza Valdovinos

Sitio estático: `index.html` y la carpeta `media/` (ordenada por proyecto: `salcobrand/`, `soul/`, `bobibobi/`, `scalex/`, etc.).

## Publicar en GitHub Pages
1. Crea un repositorio en GitHub.
2. Sube a la raíz del repositorio el contenido del zip: `index.html`, `media/`, `.nojekyll`.
3. Settings > Pages > Source: "Deploy from a branch", rama `main`, carpeta `/ (root)`.

## Cambiar o agregar piezas
En `index.html`, cada proyecto está en el arreglo `P` y las rutas de sus imágenes y videos en los objetos `IMG` y `VID` (clave `proyecto-N`, N según el orden de la lista `pcs`). Salcobrand lee los archivos de `media/salcobrand/` desde su lista `media`.
