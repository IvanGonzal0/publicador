# publicador

Página estática (GitHub Pages) que sirve como URL de redirección OAuth para la app de Meta del Publicador.

- `callback/index.html`: lee `code`, `state`, `error` y `error_description` de la URL y muestra el código para copiarlo.
- No usa analytics, scripts externos ni almacenamiento, y no envía datos a ningún lado.
