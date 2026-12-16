# ProyectoLenguajeMarcas

Proyecto de página web para una tienda de ropa online desarrollado durante el ciclo de DAW para el módulo de Lenguajes de Marcas.

> **Estado del proyecto:** En desarrollo. Actualmente la estructura base y la navegación funcionan, pero el contenido de los productos, las imágenes y algunos estilos finales se irán añadiendo poco a poco.

## Cómo funciona la página

La web está construida **únicamente con HTML y CSS puro** (sin JavaScript) y dividida en secciones para que sea fácil de mantener y escalar:

* **Página principal (`principal/index.html`):** Punto de entrada a la tienda con su propia hoja de estilos (`assets/index.css`).
* **Catálogo por género (`ropa/hombre/` y `ropa/mujer/`):** Páginas dedicadas a cada sección que comparten la plantilla visual `assets/plantillaHombreMujer.css`.
* **Categorías de prendas (`tipos/`):** Dentro de la sección de hombre hay páginas específicas para camisetas, pantalones, sudaderas y abrigos, todas conectadas a `assets/plantillaRopa.css` para mantener un diseño uniforme.

## Estructura del proyecto

* `paginas/principal/` -> Página de inicio (`index.html`).
* `paginas/ropa/` -> Secciones de hombre y mujer con sus subcarpetas de tipos de prenda.
* `paginas/assets/` -> Hojas de estilo CSS separadas según el tipo de página.
* `paginas/img/` -> Carpeta reservada para las imágenes de la tienda.

## Detalles técnicos destacados (HTML y CSS)

Como el fin de este proyecto era lograr una navegación dinámica sin usar JavaScript, se han usado ciertas técnicas algo más avanzadas:

* **Atributo `for` en `<label>`:** Permite vincular un botón visual (la etiqueta `<label>`) con un `<input type="checkbox">` oculto mediante su `id`. Al pulsar el botón, se marca o desmarca la casilla invisible y además mejora la accesibilidad.
* **Pseudoclase `:checked`:** Detecta si el *checkbox* está activado o no. Gracias a esto el menú lateral puede estar abierto o cerrado tras hacer clic.
* **Selector de hermanos (`~`):** Es la pieza clave que conecta el estado del *checkbox* con el menú. Con `#menu:checked ~ nav` el navegador busca el `<nav>` que va después del *input* y le aplica la transformación para deslizarlo en pantalla solo mientras la casilla esté marcada.
* **Transiciones y transformaciones (`transform` + `transition`):** En lugar de ocultar el menú con `display: none`, se desplaza fuera de la pantalla con `translateX(-100%)` y se trae a `0` al abrirlo, consiguiendo una animación fluida tanto al entrar como al salir.
```[cite: 2, 3]