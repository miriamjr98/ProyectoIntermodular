# Validación de Formularios con JavaScript

La validación en el lado del cliente es esencial para garantizar que los datos introducidos por el usuario sean correctos antes de procesarlos.

## Conceptos Clave de Validación
Para validar datos sin usar expresiones complejas, utilizamos propiedades básicas del lenguaje:
* **Propiedad `.value`**: Para obtener el texto que el usuario ha escrito en un campo de entrada.
* **Propiedad `.length`**: Permite verificar si un texto cumple con un mínimo de caracteres.
* **Función `isNaN()`**: Determina si un valor **no** es un número, ideal para validar campos de edad o teléfono.

## Reglas de Validación Comunes
Para que un formulario se considere válido, solemos aplicar estas condiciones:
1. **Existencia de datos**: Comprobar que el campo no esté vacío (`valor == ""`).
2. **Rangos numéricos**: Para validar una edad, por ejemplo, verificamos que el valor esté entre los límites permitidos (ej. entre 14 y 99 años).
3. **Comparación**: Asegurar que dos campos sean idénticos, como ocurre habitualmente con las contraseñas.

!!! tip "Cómo detener el envío"
    Para evitar que el navegador envíe el formulario cuando detectamos un error, la función vinculada al evento `onsubmit` debe retornar siempre `false`.

## Previsualización de validación
![Ejemplo de formulario validado](img/formulario.jpg)