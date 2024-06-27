Para el desarrollo de la funcionalidad de inicio de sesión y la gestión de imágenes médicas, se utilizó la API Orthanc. A continuación, se documenta el proceso para utilizar esta API en nuestra página web.

### ## # Uso de la API Orthanc para Inicio de Sesión

Configuración de Orthanc: Primero, se debe configurar el servidor Orthanc para permitir las conexiones desde la aplicación web. Esto incluye la configuración de usuarios y permisos necesarios para acceder a las imágenes médicas.

Autenticación de Usuarios: Se implementó un sistema de autenticación basado en tokens. A continuación se muestra un ejemplo de cómo se realiza el proceso de inicio de sesión:

- Solicitud de Autenticación: El usuario envía sus credenciales (nombre de usuario y contraseña) a un endpoint de autenticación en el servidor Orthanc.
- Validación de Credenciales: Orthanc valida las credenciales y, si son correctas, genera un token de autenticación.
- Recepción del Token: El token se envía de vuelta al cliente, que lo almacenará para futuras solicitudes.
- Uso del Token: Para acceder a las imágenes médicas y otras funcionalidades protegidas, el cliente debe incluir el token en las cabeceras de las solicitudes HTTP.
![img_analisis_hito5](https://github.com/vimsent/GRP-EKELIA-2024-PROYINF/assets/166526948/075c26ae-9d45-4df1-b2aa-dae912085e49)

- Gestión de Sesiones: Se implementó un sistema de gestión de sesiones para mantener a los usuarios autenticados y gestionar su tiempo de sesión, asegurando que las sesiones expiradas requieran una nueva autenticación.

Con estas implementaciones, la página web ofrece una experiencia segura y eficiente tanto para doctores como para pacientes, permitiéndoles acceder y manipular imágenes médicas de manera efectiva.