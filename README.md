# Mundo · 4.399 km

Mundo 3D interactivo (Three.js + WebGL): terreno procedural, reinos, ciudades, guerras, clima, estaciones y atlas geográfico.

## Estructura

```
index.html          Página y HUD
css/styles.css      Estilos
js/main.js          Motor y lógica del mundo
js/ui-menu.js       Menú móvil / reorganización de botones
data/world-map.js   Planos raster del terreno + metadatos (reinos, ciudades)
data/atlas-assets.js  Iconos, fondos y banderas
data/war-data.js    Datos de guerra
scripts/vendor.js   Copia three.js y pako a vendor/ (modo offline)
.github/workflows/pages.yml   Despliegue automático a GitHub Pages
```

## Ejecutar en local

No se puede abrir con doble clic en algunos navegadores si bloquean scripts locales; lo más fiable es un servidor estático:

```bash
npm start            # http://localhost:8080
# o bien
python3 -m http.server 8080
```

Por defecto `three.js` y `pako` se cargan desde CDN (cdnjs / jsDelivr). Para usarlos sin internet:

```bash
npm install
npm run vendor       # crea vendor/three.min.js y vendor/pako.min.js
```

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub y sube todo el contenido de esta carpeta (rama `main`).
2. En **Settings → Pages**, elige **Source: GitHub Actions**.
3. Cada `git push` a `main` despliega la app; la URL aparece en la pestaña **Actions**.

```bash
git init -b main
git add .
git commit -m "Mundo 4.399 km"
git remote add origin https://github.com/TU_USUARIO/mundo-4399km.git
git push -u origin main
```

## Cambios de esta versión

- **Terreno limpio:** se eliminaron las líneas de frontera que estaban grabadas dentro de las capas de bioma (producían rejillas y manchas verdes sueltas), las motas aisladas y los huecos circulares; los biomas (selva, pantano, sabana, magma, desierto, nieve) son ahora regiones continuas con bordes suaves. Los árboles solo aparecen dentro de su bioma.
- **Hierba más uniforme:** menos contraste en el ruido de color del suelo, para que no se vean manchas verdes aleatorias al mirar el mapa completo.
- **Lago:** la etiqueta del lago pasó del laguito del cráter (493, 14) al lago alargado con islas y bahías al final del río Montcortia, cerca de Novo (474, 84).

## Cambios de terreno de esta versión

- **Mapa y mar originales intactos** (896×896, mismo océano que el archivo original).
- **Istmo cortado:** Bulgarvia queda separada de Spikgdor por un canal de mar abierto en el borde este.
- **Pysiland:** se cortaron los caminos finos de tierra que unían las islas del archipiélago.
- **Cordilleras más altas:** factor `MTF` en `js/main.js` (1,65; pon 1.0 para la altura anterior).
- **Rendimiento en móvil:** sin antialias, resolución interna reducida, 30 fps, menos árboles.

## Ciudades y rendimiento (v4)

- **Detalle urbano al acercarte:** las manzanas se construyen ordenadas por distancia (primero lo que tienes delante), en tandas con presupuesto de tiempo y sin cancelarse a cada paso; no se reconstruye mientras vuelas a velocidad de crucero (>4,5 km/s), solo al frenar.
- **Menos calor en móvil:** radio de detalle 1,7 km (3,4 km en escritorio), sin microdetalles (balcones, toldos, cornisas), menos coches/peatones (actualizados a ~15 Hz) y subida a la GPU solo de lo usado y cada 3 tandas, en vez de ~30 MB por fotograma.
- **Resplandor nocturno:** se desvanece al entrar en la ciudad (antes dibujaba sprites gigantes sin parar).
- Ajustes en `LOWD`, `URB_RN` y `URB_STEP` (`js/main.js`, junto a `regenB`).
