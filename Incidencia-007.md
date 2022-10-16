## Incidencia 007 - Error al enviar correo en la recuperación de contraseña

### Comportamiento esperado

En caso de olvidar la contraseña de acceso a la interfaz de administración, el sistema debe permitir recuperar la contraseña desde el formulario de inicio de sesión enviando un correo con instrucciones al usuario.

### Comportamiento actual

Cuando se intenta recuperar la contraseña desde el formulario de inicio de sesión en la interfaz de administración el sistema genera un error al tratar de enviar el correo con las instrucciones.

### Pasos a reproducir

1. Ingresar a la URL http://localhost:2368/ghost para acceder a la interfaz de administración de Ghost
2. En caso de estar autenticado, en el menú principal de la interfaz hacer click en las opciones de usuario y luego en el item "Sign Out" para cerrar la sesión
4. En el formulario de inicio de sesión hacer click en el botón "Forgot?" que se encuentra dentro del campo "Password" para recuperar la contraseña

### Evidencias

[Video de la prueba](https://uniandes-my.sharepoint.com/:v:/g/personal/dc_tafur10_uniandes_edu_co/EU9QlIzbf-dNgM2l503mcRgBww699SEhZkodUA86izVvuA?e=mzWtma)

### Contexto

* **Versión de la ABP:** 3.41.1
* **Sistema operativo:** Zorin OS 16.1 
* **Navegador:** Mozilla Firefox 105.0 (64-bit)
