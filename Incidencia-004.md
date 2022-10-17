## IN004 - Permite crear un usuario apesar de la validacion erronea

### Comportamiento esperado

Al crear un usuario con un formato y dimension de imagen invalido no deberia permitir crear un usuario.

### Comportamiento actual

Cuando se ingresa al formulario de creación de usuario y se ingresa un formato o dimension no valida de imagen, sale un mensaje de error '_Validation error. cannot upload image. Please select a valid image file with square dimensions._'. Luego al recargar la pagina, se ingresa al admin con el usuario registrado.

### Pasos a reproducir

1. Ingresar a la URL http://localhost:2368/ghost/#/setup/one para acceder al proceso de creación de usuario
2. Hacer click en '_Create your account_' para avanzar al paso 2
3. Rellenar los datos en el formulario y agregar una imagen invalida (dimensiones no cuadradas 500px x 600px o formato svg)
4. Hacer click en '_Last step: Invite staff users_' y se mostrara el siguiente mensaje de error '_Validation error. cannot upload image. Please select a valid image file with square dimensions._'
5. Recargar la pagina y muestra el admin

### Evidencias

[Video de la prueba](https://uniandes-my.sharepoint.com/:v:/g/personal/ie_rodriguez_uniandes_edu_co/ESasMc_8EqtImhuxGAd7NHcB-uAdpeD92JBKAx6Vr7le8A?e=1iC0Cs)

### Contexto

* **Versión de la ABP:** 3.41.1
* **Sistema operativo:** Windows 10 Pro
* **Navegador:** Google Chrome (64-bit)
