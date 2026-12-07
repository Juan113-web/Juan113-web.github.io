# Portafolio — Juan Sebastián Gutiérrez Mayorga

Sitio estático creado con HTML, CSS y JavaScript. No necesita Node, npm ni backend.

## Estructura
- `index.html`: portafolio principal.
- `styles.css` y `script.js`: estilos y navegación.
- `proyectos/`: demos y páginas de detalle.
- `assets/img/`: piezas SVG conceptuales.
- `assets/cv/`: hoja de vida actualizada en PDF.

## Probar localmente
Abre `index.html` en el navegador. Para probar las páginas con rutas relativas, también puedes abrir una terminal en esta carpeta y ejecutar:
```bash
python -m http.server 8000
```
Después visita `http://localhost:8000`.

## Publicar en GitHub Pages
1. Crea un repositorio público llamado exactamente `Juan113-web.github.io` en la cuenta `Juan113-web`.
2. Sube el contenido de esta carpeta a la raíz del repositorio (no subas la carpeta contenedora).
3. En Settings → Pages, selecciona `Deploy from a branch`, rama `main` y carpeta `/ (root)`.
4. Espera a que termine el flujo `pages build and deployment`.
5. El sitio quedará en `https://juan113-web.github.io`.

## Proyectos y honestidad del portafolio
- `El Reino de las Sombras` es el proyecto Unity 3D entregado por Juan. La página presenta sus características, controles y un extracto del código real. No hay build WebGL, así que no se afirma que sea jugable desde el navegador.
- `PixelForge Studio` y `Planea tu viaje` enlazan a repositorios públicos existentes.
- `Mis Finanzas`, `CubeTimer` y `Sales Lab` son prototipos funcionales incluidos en este paquete para practicar y ampliar. Antes de presentarlos como proyectos propios terminados, conviene personalizar el código, entenderlo y añadir mejoras propias.
- Las piezas de diseño `Café Aurora`, `Festival Urbano` y `NOVA` son conceptos visuales creados para mostrar dirección gráfica; no son trabajos para clientes.

## Pendientes antes de publicar
- No se incluyó una fotografía personal: el archivo compartido era una oferta de empleo. Por ahora el sitio utiliza un monograma tipográfico.
- El proyecto Unity completo es demasiado grande para subirlo como un único ZIP normal a GitHub. El archivo original incluye un `.blend` de más de 100 MB; para alojarlo en GitHub hay que excluir ese archivo si no es esencial o configurar Git LFS, y revisar el límite de almacenamiento.
- En el repositorio público `country-explorer` hay una clave de API escrita directamente en el código. Revócala o rótala en el proveedor antes de volver a compartir o desplegar ese proyecto.
- La publicación todavía no se ha realizado desde esta sesión porque la conexión GitHub disponible corresponde a otra cuenta (`fodiltrader-blip`) y solo tiene permiso de lectura sobre los repositorios de `Juan113-web`. Conecta la cuenta correcta para publicar directamente.
