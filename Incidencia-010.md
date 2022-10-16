## Incidencia 010 - No se pueden seleccionar fechas futuras en la fecha de publicación de una página

### Comportamiento esperado

Cuando se crea una página, el sistema debe permitir seleccionar una fecha futura para su publicación programada.

### Comportamiento actual

Cuando se trata de seleccionar una fecha futura para la publicación de una página, el sistema sólo permite escoger fechas pasadas.

### Pasos a reproducir

1. Ingresar a la URL http://localhost:2368/ghost para acceder a la interfaz de administración de Ghost
2. En el menú principal de la interfaz hacer click en el item "Pages" para acceder al módulo de páginas
3. En la parte superior derecha del módulo hacer click en el botón "New Page" para ingresar al formulario de creación de página
4. Escribir el título de la página en el campo "Page Title"
5. Escribir una descripción de la página
6. En la parte superior derecha del formulario hacer click en el ícono de configuración para ver más detalles de la página
7. Hacer click en el ícono de calendario ubicado dentro del campo "Publish Date"

### Evidencias

[Video de la prueba](https://uniandes-my.sharepoint.com/:v:/g/personal/dc_tafur10_uniandes_edu_co/Eb4ExWjeZlRCtz8-zVPnkEABC8TB7XeMKo-2Su_ZJaanfw?e=56io38)

### Contexto

* **Versión de la ABP:** 3.41.1
* **Sistema operativo:** Zorin OS 16.1 
* **Navegador:** Mozilla Firefox 105.0 (64-bit)
