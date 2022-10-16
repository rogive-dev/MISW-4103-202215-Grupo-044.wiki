## Incidencia 008 - No hay límite de tamaño en la carga de imágenes para el perfil de usuario

### Comportamiento esperado

Al momento de actualizar la imagen de perfil o la imagen de portada de un usuario, el sistema debe realizar una validación del tamaño de la imagen.

### Comportamiento actual

Cuando se actualiza la imagen de perfil o de portada el sistema no realiza ninguna validación de tamaño, por lo tanto se puden cargar imagenes de gran tamaño.

### Pasos a reproducir

1. Ingresar a la URL http://localhost:2368/ghost para acceder a la interfaz de administración de Ghost
2. En el menú principal de la interfaz hacer click en las opciones de usuario y luego en el item "Your Profile" para modificar la imagen del perfil
4. En el formulario de usuario hacer click en el boton "Change Cover" ubicado en la parte superior derecha
5. Seleccionar una imagen de gran tamaño

### Evidencias

[Video de la prueba](https://uniandes-my.sharepoint.com/:v:/g/personal/dc_tafur10_uniandes_edu_co/EYSshDA988pOrVmhcEeiACABVUPVEC2ysDr5Zq9Jn8PDfQ?e=NgiCOR)

### Contexto

* **Versión de la ABP:** 3.41.1
* **Sistema operativo:** Zorin OS 16.1 
* **Navegador:** Mozilla Firefox 105.0 (64-bit)
