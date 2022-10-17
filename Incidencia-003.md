## IN003 - No se valida la url al actualizar un post

### Comportamiento esperado

Al actualizar un post e ingresar al panel de configuración y ingresar espacios en blanco como una url, deberia validar el url.

### Comportamiento actual

Cuando se ingresa al panel de configuración en una actualizacion de un post, se admite espacios en blanco como una url y permite actualizar.

### Pasos a reproducir

1. Ingresar a la URL http://localhost:2368/ghost para acceder a la interfaz de administración de Ghost
2. En el menú principal de la interfaz hacer click en el item "Posts" para acceder a la lista de posts
3. Seleccionar un post para editarlo
3. Hacer click en el panel de configuración (icono del engrane)
4. Ingresar espacios en blanco en el campo de url
5. Hacer click en publish

### Evidencias

[Video de la prueba](https://uniandes-my.sharepoint.com/:v:/g/personal/ie_rodriguez_uniandes_edu_co/EQ-Q38cd-KdGjoj1Xg620PcBNZKJceGet2lQTZ7d5PP_XA?e=TMgx1l)

### Contexto

* **Versión de la ABP:** 3.41.1
* **Sistema operativo:** Windows 10 Pro
* **Navegador:** Google Chrome (64-bit)
