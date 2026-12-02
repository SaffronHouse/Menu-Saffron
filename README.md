# Carta digital Saffron House

Carta para el QR de las mesas. Se publica con GitHub Pages en:
https://saffronhouse.github.io/Menu-Saffron/

## Archivos
- `index.html`: el diseño de la carta. No hace falta tocarlo.
- `menu.json`: los platos, precios, descripciones (7 idiomas) y alérgenos. **Para cambiar la carta, se edita este archivo.**
- `fotos/`: las fotos de los platos (nombre: `número-nombre.jpg`).
- `logo.jpg`: el logo del restaurante.

## Cambiar un precio
Abre `menu.json`, pulsa el lápiz, busca el plato y cambia `"precio": 13.95` (con punto, no coma). Pulsa **Commit changes**. En 1–2 minutos se actualiza la carta.

## Añadir una foto
Entra en `fotos/`, **Add file → Upload files**, sube la foto y en `menu.json` añade al plato `"foto": "fotos/nombre.jpg"`.
