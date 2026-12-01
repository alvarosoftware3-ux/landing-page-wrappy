# Wrappy · Landing page

Landing de temporada (Navidad y Año Nuevo) para **Wrappy Tortillas Wraps**.
Los pedidos y cotizaciones se hacen por WhatsApp (+57 323 4869517). No hay carrito ni pagos en línea.

## Estructura
- `index.html`: toda la página (estilos y scripts incluidos).
- `assets/img/`: fotos de producto y logo.
- `netlify.toml`: configuración de despliegue en Netlify.

## Editar
- Precios y productos: arreglo `MENU` dentro de `index.html`.
- Número de WhatsApp: constante `WA_NUMBER` en `index.html`.

## Publicar cambios
```
git add .
git commit -m "Describe el cambio"
git push
```
Netlify publica automáticamente cada `push` a `main`. La URL no cambia, así que el QR impreso sigue funcionando.
