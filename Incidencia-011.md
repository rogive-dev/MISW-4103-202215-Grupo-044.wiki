## IN011 - No permite reenviar una invitacion a un usuario colaborador

### Comportamiento esperado

Al reenviar una invitacion a un usuario colaborador deberia enviar nuevamente la invitacion al correo del usuario colaborador.

### Comportamiento actual

Cuando se elige la opcion de reenviar invitacion, sale el siguiente mensaje de error '_Error sending email! Error sending email: Failed to send email. Please check your email settings and resend the invitation._'.

### Pasos a reproducir

1. Ingresar a la URL http://localhost:2368/ghost/#/setup/one para acceder al proceso de creación de usuario
2. En el menú principal de la interfaz hacer click en el item "Staff"
3. Seleccionar una de las invitaciones y Hacer click en '_Resend_', se mostrara el siguiente mensaje de error _Error sending email! Error sending email: Failed to send email. Please check your email settings and resend the invitation._'

### Evidencias

[Video de la prueba](https://uniandes-my.sharepoint.com/:v:/g/personal/ie_rodriguez_uniandes_edu_co/EaPJpHIyzgpKnFKtpcVvfYUB7lfRew2bTwU2XIgSPkWfwg?e=H7tFG1)

### Contexto

* **Versión de la ABP:** 3.41.1
* **Sistema operativo:** Windows 10 Pro
* **Navegador:** Google Chrome (64-bit)
