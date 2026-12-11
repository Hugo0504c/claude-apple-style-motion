---
name: python-apple-style-skill
description: Estilo de animación tipo Apple (tipografía grande, textos que aparecen y suben con suavidad, palabra clave en degradado, maquetas de app en tarjetas) para vídeos hechos con código. Úsala cuando el usuario pida un vídeo, reel o anuncio animado "estilo Apple" o "como el de SurfMates"; formato, duración, fondo y contenido los decide el usuario.
---

# Animación estilo Apple

Esta skill define **solo el estilo de animación**. Todo lo demás lo decide el usuario en su petición:
- **Formato:** vertical 9:16, cuadrado 1:1, horizontal 16:9, 4:5… y su resolución.
- **Duración** y número de escenas.
- **Fondo:** oscuro, blanco, un color concreto o un degradado.
- **Colores de marca**, textos, contenido, música sí o no, idioma.

Usa exactamente lo que pida. Si algo no lo dice, no preguntes: toma un valor razonable (vertical 1080×1920, 30 s, fondo oscuro, con música) y menciónalo en una línea al entregar.

Se hace todo con código (Python, Cairo, NumPy y FFmpeg), sin créditos de IA.

## El estilo (lo que siempre se mantiene)
- **Tipografía:** Inter Display Bold en los titulares, Inter Regular en los secundarios. Titulares grandes, en torno al 10–15 % del ancho del lienzo por línea, centrados, con frases cortas que terminan en punto.
- **Acento:** la palabra o frase clave va en un degradado de dos colores de marca (por defecto azul→turquesa) y el resto en el color de texto del tema.
- **Entrada de texto:** aparece y sube (unos 50 px a 1080 de ancho, proporcional en otros tamaños) con *ease-out cubic* en 0,7 s. Las líneas se escalonan entre 0,35 y 0,7 s.
- **Salida:** se desvanece y sube un poco, o la escena termina con un fundido de 0,5 s al color del fondo.
- **Elementos de interfaz** (puntos, avatares, chips): entran con un pequeño rebote (*ease-back*) y escalonados.
- **Tarjetas y maquetas:** esquinas redondeadas (unos 56 px a 1080), borde fino semitransparente, chips en forma de píldora y botones que se pulsan (se encogen un 6 %, sale una onda y cambian de estado con un ✓).
- **Fondo:** liso, con un brillo radial muy suave del color de acento. Nada de texturas ni fotos.
- **Ritmo:** una idea por pantalla, con mucho espacio vacío. En el cierre, logo (un trazo que se dibuja solo), nombre de la marca, eslogan y una píldora de llamada a la acción.

## Temas de fondo
- **Oscuro:** fondo negro, texto blanco, tarjetas #121214. Base: `scripts/render_oscuro.py`.
- **Claro:** fondo blanco, texto #1C1C1E, tarjetas #F5F5F7, botón de la llamada a la acción negro. Base: `scripts/render_claro.py`.
- **Color** (cualquier color o degradado que pida el usuario): parte del tema que más contraste dé. Con fondos medios u oscuros, texto blanco, tarjetas en blanco con un 12–18 % de opacidad o blancas sólidas con texto oscuro, y la palabra clave en un tono claro o en blanco subrayado, para que el degradado no se pierda sobre el fondo. Cambia `background()` y `fade_black()` para que pinten y fundan a ese color. Comprueba el contraste en los fotogramas de prueba.

## Cómo adaptarlo a lo pedido
1. `pip install cairocffi --break-system-packages`. Comprueba que existen `ffmpeg` y las fuentes Inter.
2. Copia el script del tema más cercano y `scripts/audio.py`. **No reescribas el motor**: las utilidades (`rise`, `text`, `rrect`, `grad`, `background`, `fade_black` y los easings) ya funcionan. Las escenas `s1`…`s5` del script son un **ejemplo** (el anuncio de SurfMates): sustitúyelas por las escenas que encajen con la petición, en el número y la duración que se hayan pedido, y actualiza `SCENES`.
3. **Formato:** cambia `W`, `H` (y `FPS` si lo piden). Las coordenadas del ejemplo están pensadas para 1080×1920. Recoloca a partir de `W` y `H` (por ejemplo, `CX`, `H*0.4`) y escala los tamaños de letra según el ancho. En horizontal, las maquetas pueden ir a un lado y el texto al otro.
4. **Zonas seguras (estrictas en vertical):** si el usuario pide vertical (9:16, Reels, TikTok o Shorts), todo lo que hay que leer o ver (titulares, textos, logos, maquetas, botones y la píldora de llamada a la acción) va dentro de la zona segura de TikTok, que es la más restrictiva. Medidas a 1080×1920 (escálalas en proporción si cambia la resolución):
   - **Arriba:** 240 px libres (12,5 %).
   - **Abajo:** 380 px libres (20 %) en publicaciones normales; **660 px (34 %) si es un anuncio**.
   - **Lados:** 65 px a cada lado (6 %); 120 px si es un anuncio.
   - **Columna de botones (derecha):** de y=780 hacia abajo, deja 200 px libres en el borde derecho (en anuncio, 300 px desde y=840). Ahí no va texto ni la llamada a la acción.
   - **Zona útil resultante:** unos 950×1300 px, entre y=240 e y=1540. Centra el contenido en esa zona, no en el lienzo: el centro óptico queda hacia y≈890, no en y=960.
   - **Cierre:** la píldora de llamada a la acción no baja de y=1540 (y=1260 en anuncio) y no se mete en la columna de botones.
   - El fondo y los brillos sí pueden ocupar todo el lienzo.
   - Si algo no cabe, reduce el tamaño de letra, acorta la frase o divide la escena; nunca lo empujes hacia los bordes.
   - Si el usuario no dice si es anuncio, usa las medidas de publicación normal y menciónalo en una línea al entregar.
   En otros formatos, deja un margen del 6 %.
5. **Fotogramas de prueba:** `python3 render.py <carpeta> stills s1:3.0 s2:4.5 …` en los momentos con más cosas en pantalla. Revísalos en una hoja de contactos: que nada se corte, se solape ni pierda contraste. En vertical, dibuja encima de cada fotograma de prueba el rectángulo de la zona segura y la columna de botones (líneas rojas finas, solo en la hoja de contactos, nunca en el render) y corrige cualquier elemento que las cruce, también durante las animaciones de entrada con rebote.
6. **Render:** `python3 render.py <carpeta_salida> s1,s2,…` genera un MP4 por escena.
7. **Música** (si se quiere): en `audio.py`, ajusta la duración `D`, los cambios de acorde a los cortes de escena y los `pop()` a las apariciones de elementos.
8. **Unión:** concat demuxer con `-c copy`. Para añadir el audio, `-map 0:v -map 1:a -c:v copy -c:a aac -b:a 192k -shortest -movflags +faststart`.
9. Verifica con `ffprobe` la resolución y la duración, mira uno o dos fotogramas del vídeo final y entrégalo con SendUserFile, con un resumen breve.

## Notas
- `cairocffi` devuelve `text_extents` como tupla. Los scripts ya incluyen el parche con namedtuple, así que no lo quites.
- Esta skill no genera metraje real. Si lo piden, ofrece generarlo con un modelo de vídeo y avisa de lo que cuesta en créditos.
