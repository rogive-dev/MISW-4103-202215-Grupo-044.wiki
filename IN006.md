## Incidencia 006 - Error en la creación de etiqueta con nombres de longitud mayor a 191 caracteres

### Comportamiento esperado

Al tratar de crear una etiqueta con un nombre cuya longitud sea mayor a 191 caracteres, el sistema debe mostrar un mensaje de error indicando que la longitud debe ser menor a los 191 caracteres. Una vez que se haya corregido la longitud, el sistema debe permitir guardar la etiqueta sin necesidad de recargar la página o volver a ingresar al formulario de creación de etiqueta.

### Comportamiento actual

Cuando se trata de crear una etiqueta con un nombre cuya longitud es mayor a 191 caracteres, el sistema muestra un mensaje de error indicando que el nombre debe ser menor a dicha longitud. Sin embargo, cuando la longitud en el nombre se corrige, el sistema no permite guardar la etiqueta a menos que se vuelva a ingresar al formulario de creación.

### Pasos a reproducir

1. Ingresar a la URL http://localhost:2368/ghost para acceder a la interfaz de administración de Ghost
2. En el menú principal de la interfaz hacer click en el item "Tags" para acceder al módulo de etiquetas
3. En la parte superior derecha del módulo de etiquetas hacer click en el botón "New Tag" para ingresar al formulario de creación de etiqueta
4. En el campo "Name" del formulario escribir un nombre con una longitud mayor a 191 caracteres
5. En la parte superior derecha del formulario hacer click en el botón "Save" para guardar la etiqueta
6. Después de que aparezca el mensaje de error indicando que la longitud en el nombre es demasiado grande, escribir un nombre con una longitud menor a 191 caracteres
7. En la parte superior derecha del formulario hacer click en el botón "Retry" para intentar guardar de nuevo la etiqueta

### Evidencias

[Video de la prueba](https://uniandes-my.sharepoint.com/:v:/g/personal/dc_tafur10_uniandes_edu_co/EZDUzHokDihMqietNQEnE0gBGJyPMXZeeAXz7MOdIQ_RNA?e=yrZmO8)

### Contexto

* **Versión de la ABP:** 3.41.1
* **Sistema operativo:** Zorin OS 16.1 
* **Navegador:** Mozilla Firefox 105.0 (64-bit)
