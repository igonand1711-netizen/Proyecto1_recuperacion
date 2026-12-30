# Proyecto1_recuperacion

## Tabla de campos (comprobar con el JSON de datos/)
| Campo en el JSON | Tipo | Significado |
|---|---|---|
| name.common | texto | Nombre del pais |
| capital | lista de texto | Capital |
| region / subregion | texto | Zona del mundo |
| population | numero | Habitantes |
| area | numero | Superficie en km² |
| languages | objeto | Idiomas |
| currencies | objeto | Moneda |
| cca2 | texto | Codigo de dos letras |
| flags.png | URL | Imagen de la bandera |

## Lenguajes y estandares
| Lenguaje | Tipo | Para que lo uso | Version o estandar | Quien lo mantiene |
|---|---|---|---|---|
| HTML | Marcas | Estructura de las paginas | HTML Living Standard | WHATWG |
| CSS | Hojas de estilo | Aspecto y adaptacion a pantallas | Modulos CSS (sin version unica) | W3C (CSS Working Group) |
| Markdown | Marcas ligero | Este README | GitHub Flavored Markdown | GitHub (basado en CommonMark) |
| JSON | Intercambio de datos | Respuestas guardadas en datos/ | RFC 8259 / ECMA-404 | IETF / Ecma International |

## HTML de antes y de ahora
En la cabecera de mis paginas uso `<header>` y `<nav>`. En HTML 4.01 no existian y lo habria hecho con `<div id="cabecera">` y `<div id="menu">`.

Las dos versiones comparten la sintaxis de etiquetas y atributos, y elementos como `<h1>`, `<ul>` y `<a>`. Ahora gano significado: el navegador y los lectores de pantalla saben que es la cabecera y que es la navegacion sin depender de un nombre que yo me invente.

## Hoja de estilos
Todas las paginas enlazan `css/styles.css`. El color principal esta definido una sola vez en `--primario`, asi que al cambiarlo se actualizan los titulos, el menu, los enlaces, el boton y la cabecera de la tabla en todo el sitio. El modo oscuro tiene su propio valor.
