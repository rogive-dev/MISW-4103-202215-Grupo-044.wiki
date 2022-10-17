## IN005 - No permite invitar a un usuario colaborador

### Comportamiento esperado

Al crear una invitacion a un usuario colaborador deberia enviar la invitacion al correo del usuario colaborador.

### Comportamiento actual

Cuando se crea una invitacion a un usuario colaborador, sale el siguiente mensaje de error '_Error sending email! Error sending email: Failed to send email. Reason: Can't send mail - all recipients were rejected. Please check your email settings and resend the invitation_'.

### Pasos a reproducir

1. Ingresar a la URL http://localhost:2368/ghost/#/setup/one para acceder al proceso de creación de usuario
2. En el menú principal de la interfaz hacer click en el item "Staff"
3. Hacer click en '_Invite people_'
4. Ingresar un correo y un role para el usuario colaborador, se mostrara el siguiente mensaje de error '_Error sending email! Error sending email: Failed to send email. Reason: Can't send mail - all recipients were rejected. Please check your email settings and resend the invitation_'

### Evidencias

[Video de la prueba](https://uniandes-my.sharepoint.com/:v:/g/personal/ie_rodriguez_uniandes_edu_co/ETjPnbIS56hMi0L2xfF_s7MBavVv0s8qOwmkjOYuO8mRAw?e=EFwNo1)

### Contexto

* **Versión de la ABP:** 3.41.1
* **Sistema operativo:** Windows 10 Pro
* **Navegador:** Google Chrome (64-bit)
