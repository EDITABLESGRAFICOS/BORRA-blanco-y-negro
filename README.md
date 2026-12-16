# Borra blanco y negro · EDITABLESGRAFICOS

Herramienta de **EDITABLESGRAFICOS** para quitar el fondo **negro**, **blanco** o **de cualquier color** de un diseño y exportarlo en **PNG transparente a 300 dpi**, listo para DTF.

- **Cualquier color de fondo:** además de negro y blanco, elige «Otro»: la app propone el color más frecuente del borde, o lo tomas con el **cuentagotas** haciendo clic sobre la imagen.
- **Mejorar con IA al agrandar:** antes de llevar el diseño a cm, [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) reconstruye bordes y detalles en lugar de estirarlo. Usa la placa de video (WebGPU) si está disponible.
- **Solo el fondo:** borra el negro (o el blanco) conectado con los bordes de la imagen y respeta el que está dentro del diseño: contornos, ojos, letras. Si lo desactivas, borra ese color en toda la imagen.
- **Bordes limpios:** contrae el borde 0 a 4 px y corrige el color del filo para que no quede halo gris o negro al imprimir.
- **Semitono para brillos y degradados:** los brillos, humos, sombras y degradados que se funden con el fondo se convierten en puntos sólidos (redondos, cuadrados o líneas) con la lineatura (LPI) y el ángulo que elijas, en lugar de cortarse. Ideal para estampar sobre prenda negra.
- **Sin semitransparencias:** cada píxel queda 100% visible o 100% transparente.
- **Tamaño en cm:** escalas el diseño al ancho final (con medidas rápidas para bolsillo, pecho, frente y espalda) y la app muestra el alto, los píxeles y un aviso si la imagen se agranda demasiado.
- **Vista previa en vivo:** comparador antes y después, zoom al 100% y 200%, y vista sobre cuadros, negro, blanco o el color de la prenda.
- **Todo en tu navegador:** las imágenes no se suben a ningún servidor.

## Cómo se usa

1. Arrastra el diseño, elígelo con el botón o pégalo con **Ctrl+V**.
2. Elige qué color es el fondo: **Negro**, **Blanco** u **Otro**. Con «Otro», revisa el color propuesto o usa el **Cuentagotas** y haz clic sobre el fondo en la vista previa.
3. Ajusta la **tolerancia**: más alta borra también los grises cercanos.
4. Deja activado **Solo el fondo** para respetar el negro o blanco que forma parte del diseño.
5. En **Bordes limpios**, 1 px de contracción y la corrección de color suelen alcanzar.
6. **Semitono (opcional):** activa «Convertir degradados en puntos» si el diseño tiene brillos o degradados que se funden con el fondo.
   - **Forma:** redondo, cuadrado o línea.
   - **Lineatura:** entre 35 y 55 LPI suele ir bien para DTF; menos LPI da puntos más grandes y firmes.
   - **Ángulo:** 22,5° es un buen punto de partida.
   - **Sólido desde:** desde qué intensidad el color queda sólido, sin puntos.
   
   Con el semitono activo, los ajustes de «Bordes limpios» no se usan: el borde lo resuelve el semitono.
7. Escribe el **ancho final en cm**. Si la imagen se agranda mucho, activa **Mejorar con IA al agrandar** (la primera vez descarga el motor y el modelo; después queda guardado). Revisa la vista previa con **100%**.
8. Toca **Descargar PNG 300 dpi**.

Si la imagen es chica para el tamaño pedido, la app avisa y sugiere activar la mejora con IA. Límite de la IA: imágenes de hasta unos 2500 × 2500 px de entrada.

## Publicarla con GitHub Pages

En el repositorio: **Settings → Pages** → *Source:* «Deploy from a branch» → *Branch:* `main` y `/ (root)` → **Save**. En uno o dos minutos aparece la dirección de la app.

Para probarla en tu computadora puedes abrir `index.html` con doble clic, pero la **mejora con IA** solo funciona desde GitHub Pages o un servidor local: abre una terminal en la carpeta, ejecuta `python -m http.server 8000` y entra a `http://localhost:8000`.

## Estructura

```
index.html                 La app completa (página, estilos y código)
assets/                    Logo y favicon de EDITABLESGRAFICOS
models/                    Real-ESRGAN en formato ONNX (para «Mejorar con IA»)
vendor/ort/                ONNX Runtime Web 1.22.0 (motor de IA)
coi-serviceworker.js       Activa el modo multihilo de la IA en GitHub Pages
THIRD_PARTY_LICENSES.md    Licencias de los componentes externos
```

## Licencias

- **La app** (diseño, código y marca): © EDITABLESGRAFICOS. Todos los derechos reservados.
- **Real-ESRGAN:** licencia BSD-3-Clause, permite uso comercial.
- **ONNX Runtime Web:** licencia MIT.
- **coi-serviceworker:** licencia MIT.

Los textos completos están en [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md).
