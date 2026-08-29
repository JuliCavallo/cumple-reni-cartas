# Cartas de Cumpleaños

Página estática con una colección de cartas de cumpleaños. Cada sobre se abre
para mostrar una carta escrita a mano sobre papel con washi tape y una ramita.

Implementa el diseño `Cartas de Cumpleaños v2.dc.html` de Claude Design como
HTML/CSS/JS plano — sin runtime ni dependencias, sólo Google Fonts.

## Estructura

```
index.html      la página entera (marcado + estilos + lógica)
letters.json    el contenido: quién firma cada carta y qué dice
assets/         WebP: sobres cerrados/abiertos, papel, corazones, ramitas, cinta
.nojekyll       evita que GitHub Pages procese el sitio con Jekyll
```

## Ver en local

```sh
python3 -m http.server 8000
# abre http://localhost:8000
```

Hace falta un servidor: abrir `index.html` con `file://` funciona, pero es mejor
servirlo para que las rutas se comporten igual que en producción.

## Publicar en GitHub Pages

```sh
git init -b main
git add -A
git commit -m "Cartas de cumpleaños"
gh repo create cartas-cumpleanos --public --source=. --push
```

Después, en el repo: **Settings → Pages → Source: Deploy from a branch**,
rama `main`, carpeta `/ (root)`. En un minuto queda en
`https://<usuario>.github.io/cartas-cumpleanos/`.

Como todo son ficheros estáticos y las rutas a `assets/` son relativas, funciona
igual en la raíz del dominio que en un subdirectorio de proyecto.

## Escribir las cartas

Todo el contenido vive en `letters.json`. No hace falta tocar `index.html`.

```json
{
  "headline": "Feliz cumpleaños",
  "subhead": "Una colección de cartas escritas por la gente que te quiere.",
  "letters": [
    {
      "author": "Mamá",
      "greeting": "Hola, linda.",
      "body": [
        "Cada cadena del array es un párrafo.",
        "Se renderiza como un <p> aparte."
      ]
    }
  ]
}
```

- `author` — obligatorio. Se usa en tres sitios: la etiqueta del sobre
  («De Mamá»), el título de la carta y la firma («— Mamá»).
- `body` — obligatorio. Un elemento por párrafo.
- `greeting` — opcional. Si la carta ya trae su propio saludo dentro del texto,
  se deja vacío y no se inventa ninguno.
- `images` — opcional. Lista de fotos que acompañen la carta; se muestran como
  copias impresas pegadas al papel con un trozo de cinta. Apiladas en móvil y,
  si son dos, una al lado de la otra desde tablet. Cada elemento puede ser una
  ruta suelta o `{ "src": "ruta", "caption": "pie" }`; el pie se escribe a mano
  en el margen blanco de la copia. También se acepta `"image": "ruta"` para una
  sola. Si falta, no se muestra nada.
- `headline` / `subhead` — el texto de la portada.

El número de cartas es simplemente la longitud de `letters`. El sobre, el color
de fondo, la ramita y la cinta se reparten por posición, así que añadir o quitar
cartas los redistribuye solo.

Si el JSON está mal formado o falta, la página lo dice en la portada en vez de
quedarse en blanco.

`TINTS`, en `index.html`, son los 9 colores de fondo de la carta abierta.

## Cómo está montado el sobre abierto

La carta abierta es una pila de tres capas que se apilan en este orden:

```
open-0X.webp          fondo del sobre        z-index 1
.paper (HTML)         el papel con el texto  z-index 2
open-shadow.webp      sombra de la cavidad   z-index 3
open-0X-front.webp    solapa delantera       z-index 5
```

Las tres capas salen del **mismo render**, recortadas por la línea en V del
bolsillo, así que encajan al píxel. Los nueve colores son ese render rotado de
tono para casar con su `closed-0X` correspondiente: la geometría es idéntica en
todos. La sombra es neutra y cae siempre sobre papel crema, por eso se comparte
un único fichero.

Los sobres se asignan en ciclo de 9 (`closed-01…09`), así que puedes añadir
tantos autores como quieras sin tocar las imágenes.
