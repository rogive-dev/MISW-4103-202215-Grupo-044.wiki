## IN002 - No se contabiliza los caracteres especiales cuando se crea un nuevo post

### Comportamiento esperado

Al crear un post e ingresar contenido con caracteres especiales, debería contabilizar las palabras.

### Comportamiento actual

Cuando se ingresa contenido con caracteres especiales, el contador de palabras no funciona.

### Pasos a reproducir

1. Ingresar a la URL http://localhost:2368/ghost para acceder a la interfaz de administración de Ghost
2. En el menú principal de la interfaz hacer click en el item "Posts" para acceder a la lista de posts
3. Hacer click en el boton "New post"
4. Ingresar un titulo para el post y luego ingresar contenido con caracteres especiales, en este caso ingresar cualquiera de estos caracteres (μ#$"$%/&), no se contabilizan las palabras en el contador de la esquina inferior derecha.

### Evidencias

[Video de la prueba](https://uniandes-my.sharepoint.com/:v:/g/personal/ie_rodriguez_uniandes_edu_co/EQ-Q38cd-KdGjoj1Xg620PcBNZKJceGet2lQTZ7d5PP_XA?e=TMgx1l)

### Contexto

* **Versión de la ABP:** 3.41.1
* **Sistema operativo:** Windows 10 Pro
* **Navegador:** Google Chrome (64-bit)
