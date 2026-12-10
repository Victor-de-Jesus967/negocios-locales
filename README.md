# Negocios locales — portafolio de demostración

Cinco sitios independientes, estáticos y adaptables. No requieren npm, compilación ni servidor de aplicaciones. Las imágenes son ilustraciones SVG originales, alojadas en cada carpeta. Las marcas y precios son de muestra; no representan negocios confirmados.

## Vista local

Desde esta carpeta: `python -m http.server 8000` (o `py -m http.server 8000` en Windows). Abre http://localhost:8000/. Cada subcarpeta es autónoma salvo el enlace opcional al portafolio.

## Publicación en GitHub Pages (solo demostraciones)

1. Crea exclusivamente un repositorio nuevo llamado `negocios-locales`, público si usas GitHub Free. No inicialices con README si vas a usar el script.
2. Sube `index.html`, `.nojekyll`, `README.md` y las cinco carpetas. Opcionalmente usa el script `publicar.py` desde esta carpeta. No usa tokens incrustados ni modifica otros repositorios.
3. En el repositorio nuevo, Settings → Pages → Build and deployment → Deploy from a branch → main → /(root) → Save. El script intenta configurar Pages únicamente en el repositorio que acaba de crear y te indicará si hay que hacerlo manualmente.
4. Abre la URL que GitHub muestre. No se confirma la publicación hasta que Pages la indique.

## Personalización

Cada carpeta contiene su README. Edita nombre y textos en HTML, precios visibles y atributos data-price de las tarjetas, y datos de contacto en js/config.js. No hay fuentes externas, cookies de seguimiento, base de datos ni formulario que envíe datos. La selección es temporal, no un pedido. El estado se pierde al recargar.

## Uso comercial y dominios

GitHub Pages limita el alojamiento de negocios en línea y sitios destinados principalmente a facilitar transacciones comerciales. Este portafolio solo contiene demostraciones. Para un sitio comercial operativo, utiliza un proveedor de alojamiento que permita tal uso. Puedes copiar una carpeta completa a otro repositorio y vincular un dominio en su nuevo proveedor. No uses rutas absolutas; adapta el enlace del pie de página al separar una carpeta.

Documentación: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site · https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits · https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages
