## Incidencia 009 - No se puede revocar la invitación de un usuario

### Comportamiento esperado

El sistema debe permitir revocar la invitación de un usuario colaborador antes de que este la acepte.

### Comportamiento actual

Cuando se intenta revocar la invitación de un usario colaborador el sistema no realiza ninguna acción ni tampoco muestra algún mensaje de error.

### Pasos a reproducir

1. Ingresar a la URL http://localhost:2368/ghost para acceder a la interfaz de administración de Ghost
2. En el menú principal de la interfaz hacer click en el item "Staff" para agregar usuarios colaboradores
3. En la parte superior derecha del módulo hacer click en el botón "Invite People" para invitar a un colaborador
4. En el cuadro de diálogo llenar el campo "Email Address" con la dirección de correo electrónico del nuevo colaborador
5. Hacer click en el botón "Send Invitation Now" para enviar la invitación
6. Recargar la página para ver las invitaciones enviadas
7. En la invitación recién enviada hacer click en el botón "RESEND" para enviar de nuevo la invitación
8. Hacer click en el botón "REVOKE" para revocar la invitación

### Evidencias

[Video de la prueba](https://uniandes-my.sharepoint.com/:v:/g/personal/dc_tafur10_uniandes_edu_co/Ee4xNv0ZbBRGh894AukoPRYBKj00uFiT3La5EydCvEsFVQ?e=w2X927)

### Contexto

* **Versión de la ABP:** 3.41.1
* **Sistema operativo:** Zorin OS 16.1 
* **Navegador:** Mozilla Firefox 105.0 (64-bit)
