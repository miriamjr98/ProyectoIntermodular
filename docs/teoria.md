# Fundamentos del DOM
El DOM (Document Object Model) permite a JavaScript modificar el aspecto y contenido de la web.

## El Manejador Semántico
Es la mejor forma de trabajar porque separa el código HTML de la lógica de JavaScript. Para usarlo correctamente, recuerda:
* Se debe usar `window.onload` para asegurar que la página esté cargada.
* Permite el uso de la palabra clave `this` para referirse al elemento clicado.

## Estilos CSS en JavaScript
Cuando modificamos el diseño desde JS, no usamos guiones. Usamos la técnica **camelCase**:
* En CSS: `background-color`
* En JS: `element.style.backgroundColor`

!!! danger "Importante"
    JavaScript interpreta el guion como un signo de resta, por eso es obligatorio usar camelCase.