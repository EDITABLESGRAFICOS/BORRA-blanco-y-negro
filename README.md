# Borra blanco y negro · EDITABLESGRAFICOS

Herramienta de **EDITABLESGRAFICOS** para quitar el fondo **negro** o **blanco** de un diseño y exportarlo en **PNG transparente a 300 dpi**, listo para DTF.

- **Solo el fondo:** borra el negro (o el blanco) conectado con los bordes de la imagen y respeta el que está dentro del diseño: contornos, ojos, letras. Si lo desactivas, borra ese color en toda la imagen.
- **Bordes limpios:** contrae el borde 0 a 4 px y corrige el color del filo para que no quede halo gris o negro al imprimir.
- **Semitono para brillos y degradados:** los brillos, humos, sombras y degradados que se funden con el fondo se convierten en puntos sólidos (redondos, cuadrados o líneas) con la lineatura (LPI) y el ángulo que elijas, en lugar de cortarse. Ideal para estampar sobre prenda negra.
- **Sin semitransparencias:** cada píxel queda 100% visible o 100% transparente.
- **Tamaño en cm:** escalas el diseño al ancho final (con medidas rápidas para bolsillo, pecho, frente y espalda) y la app muestra el alto, los píxeles y un aviso si la imagen se agranda demasiado.
- **Vista previa en vivo:** comparador antes y después, zoom al 100% y 200%, y vista sobre cuadros, negro, blanco o el color de la prenda.
- **Todo en tu navegador:** las imágenes no se suben a ningún servidor.

## Cómo se usa

1. Arrastra el diseño, elígelo con el botón o pégalo con **Ctrl+V**.
2. Elige qué color es el fondo: **Negro** o **Blanco**.
3. Ajusta la **tolerancia**: más alta borra también los grises cercanos.
4. Deja activado **Solo el fondo** para respetar el negro o blanco que forma parte del diseño.
5. En **Bordes limpios**, 1 px de contracción y la corrección de color suelen alcanzar.
6. **Semitono (opcional):** activa «Convertir degradados en puntos» si el diseño tiene brillos o degradados que se funden con el fondo.
   - **Forma:** redondo, cuadrado o línea.
   - **Lineatura:** entre 35 y 55 LPI suele ir bien para DTF; menos LPI da puntos más grandes y firmes.
   - **Ángulo:** 22,5° es un buen punto de partida.
   - **Sólido desde:** desde qué intensidad el color queda sólido, sin puntos.
   
   Con el semitono activo, los ajustes de «Bordes limpios» no se usan: el borde lo resuelve el semitono.
7. Escribe el **ancho final en cm** y revisa la vista previa con **100%**.
8. Toca **Descargar PNG 300 dpi**.

Si la imagen es chica para el tamaño pedido, la app avisa: conviene mejorarla antes con el **Mejorador de imágenes con IA** de EDITABLESGRAFICOS.

## Publicarla con GitHub Pages

En el repositorio: **Settings → Pages** → *Source:* «Deploy from a branch» → *Branch:* `main` y `/ (root)` → **Save**. En uno o dos minutos aparece la dirección de la app.

Para probarla en tu computadora también puedes abrir `index.html` con doble clic.

## Estructura

```
index.html     La app completa (página, estilos y código)
assets/        Logo y favicon de EDITABLESGRAFICOS
```

© EDITABLESGRAFICOS. Todos los derechos reservados.
