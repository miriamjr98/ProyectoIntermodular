# Interacción y Eventos

Los eventos son acciones que ocurren en el navegador.

## Eventos de Ratón

Podemos programar diferentes comportamientos según el tipo de clic:
1. **Clic simple (`onclick`)**.
2. **Doble clic (`ondblclick`)**.

## Eventos de Teclado

El evento `onkeypress` permite detectar qué tecla ha pulsado el usuario. Por ejemplo, la tecla **Enter** se identifica con el código `13`.

## Ejemplo de Código
Aquí tienes cómo se programa un evento de ratón básico:

```javascript
const boton = document.getElementById("miBoton");
boton.onclick = function() {
    alert("¡Has hecho clic!");
};
```