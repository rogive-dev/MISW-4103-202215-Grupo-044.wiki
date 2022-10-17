## IN001 - Error al acceder al recurso 'help' de la barra de navegación del sitio desde el admin

### Comportamiento esperado

Al acceder en la opción de visualizar sitio, se mostrara el home del sitio. Luego al acceder al recurso 'help' en la barra de navegación se espera que se redirija a la pagina de documentacion de Ghost.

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
* **Sistema operativo:** Zorin OS 16.1 Sistema operativo: Windows 10 Pro
* **Navegador:** Google Chrome (64-bit)
