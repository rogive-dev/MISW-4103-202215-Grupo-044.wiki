## IN001 - Error al acceder al recurso 'help' de la barra de navegación del sitio desde el admin

### Comportamiento esperado

Al acceder en la opción de ver sitio, se mostrara el home del sitio. Luego al acceder al recurso 'help' en la barra de navegación se espera que se redirija a la pagina de documentacion de Ghost.

### Comportamiento actual

Cuando se ingresa a la opción de ver sitio, se muestra el home del sitio. Luego al acceder al recurso 'help' en la barra de navegación, se muestra el siguiente mensaje de error '_La página ghost.org ha rechazado la conexión_'.

### Pasos a reproducir

1. Ingresar a la URL http://localhost:2368/ghost para acceder a la interfaz de administración de Ghost
2. En el menú principal de la interfaz hacer click en el item "View site" para acceder al sitio
3. En la barra de navegación hacer click en el recurso "help" para ser redirigido a la documentacion de Ghost
4. Se observa el siguiente mensaje de error '_La página ghost.org ha rechazado la conexión_'.

### Evidencias

[Video de la prueba](https://uniandes-my.sharepoint.com/:v:/g/personal/ie_rodriguez_uniandes_edu_co/EdWoq_4vZMtGqDrWeyHYrV0B5KPZNavK-YaNAbkLHP8heg?e=uw4j5b)

### Contexto

* **Versión de la ABP:** 3.41.1
* **Sistema operativo:** Windows 10 Pro
* **Navegador:** Google Chrome (64-bit)
