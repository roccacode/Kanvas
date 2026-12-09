# Fork de roccacode

Fork de [XMihura/Kanvas](https://github.com/XMihura/Kanvas) (MIT) para las herramientas internas de roccacode.

Cambios respecto al original (mantenerlos mínimos para poder traer upstream):

- `kanvas.html`: **tema oscuro por defecto** (Linear es dark-first; una preferencia guardada sigue mandando), neutros de gris cálido, acento índigo, bordes de baja opacidad y tipografía Inter según el sistema `rocca-ui`
  (estilo Linear), con las tarjetas de estado más atenuadas en oscuro. Los valores se definen en OKLCH y se guardan convertidos a
  hex/rgb, porque los tests de contraste del repo leen hexadecimales. Los colores de estado son los de upstream (los tests exigen que
  los colores de grupo se distingan de ellos). Solo se tocan las variables de `:root` / `[data-theme="dark"]` y la mezcla de las tarjetas.
- El puente con el Project de GitHub y con T3 Code vive en el repo `welovescreenshots` (`tools/kanvas/puente.py`), no aquí.

Para traer cambios de upstream: `git remote add upstream https://github.com/XMihura/Kanvas && git fetch upstream && git merge upstream/main`.

## Filtros (Board)
- Los chips de estado son multiselección (clic suma/quita; Shift = solo ese); chip «All» los limpia.
- Fila de chips de equipo (`#gchips`) para filtrar por grupo.
- Tema oscuro por defecto.
