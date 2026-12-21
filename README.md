# Nuevo León · Análisis de votación 2021–2024 · MC

Sitio estático (HTML + JavaScript, sin servidor ni compilación) para focalización electoral de MC en Nuevo León: resumen estatal, alcaldías 2021–2024, fichas de los municipios del área metropolitana, geovisor por sección, tabla filtrable y reportes PDF/CSV.

## Archivos
| Archivo | Contenido |
|---|---|
| `index.html` | La página completa (estilos y lógica). |
| `secciones.js` | Polígonos de secciones con resultados 2021/2024, censo 2020 y estructura. |
| `distritos.js` | Polígonos de los 26 distritos locales 2024. |
| `municipios.js` | Límites municipales. |
| `leaflet.js`, `leaflet.css` | Leaflet 1.9.4 (mapa). |
| `jspdf.js` | jsPDF 2.5.2, para los reportes y fichas PDF. |
| `fuentes.js` | Tipografías Montserrat y Anton (OFL) embebidas. |

## Publicar con GitHub Pages
1. Sube todos los archivos a la raíz del repositorio (rama `main`).
2. **Settings → Pages → Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. Quedará en `https://<usuario>.github.io/<repositorio>/`.

También funciona abriendo `index.html` con doble clic, con todos los archivos en la misma carpeta.

## Notas
- Los mapas base Claro, Calles y Satélite requieren internet; "Neutro" funciona sin conexión.
- Si el repositorio es público, los datos (incluida la estructura por sección) quedan visibles para cualquiera.
- Bloques inferidos de las columnas de coalición de cada base; no sustituyen los cómputos oficiales.

## Licencias de terceros
Leaflet (BSD-2-Clause), jsPDF (MIT), Montserrat y Anton (SIL Open Font License 1.1).
