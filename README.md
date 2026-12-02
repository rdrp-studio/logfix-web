# LOGFIX · web

Web de presentación y política de privacidad de LOGFIX (RDRP Studio).

- `index.html` (español) y `en.html`, `de.html`, `fr.html`, `it.html`, `pt.html`.
- `logfix-privacidad-xx.html`: política de privacidad en cada idioma.
- `privacy.html`: la dirección que abre la app; lleva a la política en el idioma del usuario.
- `img/`: icono, imagen principal, imagen para redes (`og.jpg`) y capturas por idioma (`img/<idioma>/NN.webp`).
  Si falta una captura en un idioma, se usa la española.

Las páginas se generan con los scripts de `LOGFIX/web/tools` (`texts.py`, `privacy.py`, `build.py`, `frame.py`).

Publicación: sube estos archivos a la raíz del repositorio `rdrp-studio/logfix-web` y activa Pages
en Settings → Pages (rama `main`, carpeta `/ (root)`). Quedará en https://www.rdrp-studio.com/logfix-web/
