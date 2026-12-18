# Tarjeta de Navidad de física

Tarjetas de Navidad animadas que llevan el nombre de quien las envía. Hay dos versiones:

| Árbol de ecuaciones 3D | Árbol ASCII 3D |
|---|---|
| ![Árbol de ecuaciones](arbol-ecuaciones.gif) | ![Árbol ASCII](tarjeta.gif) |
| [Abrir](https://jennsusksj.github.io/tarjeta-navidad/) | [Abrir](https://jennsusksj.github.io/tarjeta-navidad/ascii.html) |

## Cómo usarla (sin instalar nada)

1. Abre la tarjeta y escribe tu nombre.
2. Toca **Copiar mi link**.
3. Envíalo. Quien lo abra verá la tarjeta con tu nombre.

El nombre viaja en el link: `.../tarjeta-navidad/?de=Tu nombre`

Para un correo: pega el GIF y debajo tu link, porque los correos no ejecutan animaciones con código.

## Cómo hacer tu propia versión

1. Toca **Fork** para copiar el repositorio a tu cuenta.
2. Edita el archivo. Cada uno tiene arriba la sección "1. LO QUE PUEDES CAMBIAR".
   - En `index.html` las ecuaciones están en la lista `FILAS`, escritas en LaTeX: `\R{...}` rojo, `\G{...}` verde, `\Y{...}` dorado.
   - En `ascii.html` cambias colores y velocidad de giro.
3. En **Settings > Pages** elige la rama `main` y guarda.

## Cómo funciona

Las dos son geometría 3D: cada elemento tiene una posición (x, y, z) sobre un cono que gira. En cada cuadro se rota alrededor del eje vertical, se proyecta en perspectiva (lo lejano se divide por una distancia mayor) y lo que queda atrás se ve más pequeño y tenue.

- **Ecuaciones:** cada ecuación se escribe con [KaTeX](https://katex.org/) y siempre mira hacia la cámara. Las bolas y la guirnalda en hélice se dibujan en un canvas.
- **ASCII:** unos 200.000 puntos con su normal. Por cada celda gana el punto más cercano (z-buffer), su brillo se calcula con el producto punto entre la normal y la luz, y ese brillo escoge la letra, de `.` a `@`.

## Licencia

MIT. Puedes usarla, cambiarla y compartirla conservando el aviso de licencia.

Realizado por [NEXUS Semillero](https://www.instagram.com/nexussemillero/) · Creado por [@Jennsusksj](https://github.com/Jennsusksj)
