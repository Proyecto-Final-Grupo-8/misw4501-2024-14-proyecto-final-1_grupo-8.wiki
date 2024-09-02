
![Entrega Semana 4 1](https://github.com/user-attachments/assets/c4f1a756-6ae7-4430-9f95-c1caa88eaede)

![Entrega Semana 42](https://github.com/user-attachments/assets/f1dce879-b08b-4fce-842a-a3adeda747da)

![Entrega Semana 43](https://github.com/user-attachments/assets/33e9f5a2-b19d-4051-9e21-8240adea8c4d)

## Pruebas de Arquitectura

|Item  |Descripción|
|---------|-----------|
|Titulo del Experimento | Prueba de Autenticación y Autorización del sistema de seguridad|
|Propósito del experimento| Validar que el sistema de autenticación y autorización funcione correctamente en el entorno de arquitectura por niveles, asegurando que los usuarios autenticados puedan acceder a los recursos autorizados y que los usuarios no autorizados sean bloqueados. |
|Resultados Esperados|Los usuarios autenticados y autorizados deberían poder acceder a los recursos protegidos. Los usuarios no autenticados o no autorizados deben recibir un error adecuado (por ejemplo, 401 o 403). El sistema debe mantener registros precisos de las solicitudes, y los tokens JWT deben ser validados correctamente.|
|Recursos Requeridos|- Sistema con arquitectura por niveles implementado.<br>- Servicios de autenticación configurados (JWT).<br>- Bases de datos configuradas con usuarios y permisos adecuados.<br>- Herramientas de prueba como Postman o Curl para enviar solicitudes.<br>- Sistema de registro (logging) para capturar intentos de acceso.|
|Elementos de Arquitectura Involucrados|- Capa de Autenticación .<br>- Capa de Lógica de Negocio .<br>- Capa de Acceso a Datos. |
|Esfuerzo Estimado. | Aproximadamente 20 horas, incluyendo la configuración del entorno de prueba, ejecución de pruebas, y análisis de resultados.|

|Item|Descripción|
|-----|-----|
|Punto de sensibilidad|Seguridad del flujo de autenticación y autorización, especialmente la integridad del JWT y la correcta verificación de permisos en cada capa del sistema.|
|Historia de arquitectura|- hu003: Autenticaci%C3%B3n de Usuarios<br> - hu005: Implementaci%C3%B3n de Separaci%C3%B3n de Datos <br>|
|Nivel de incertidumbre|Moderado. La arquitectura está implementada, pero se deben probar todos los posibles puntos de fallo, especialmente en la validación de tokens y el manejo de sesiones expiradas.|


|Patrones de Arquitectura Asociados al Experimento|Descripción|
|-----|-----|
|Autenticación y Autorización| Controla el acceso a los recursos a través de la verificación de identidad (autenticación) y la gestión de permisos (autorización). Utiliza JWT para autenticar usuarios y controlar el acceso a las diferentes capas de la aplicación.|
|N Capas|Implementa múltiples capas de seguridad para proteger el sistema desde diferentes ángulos, incluyendo validaciones en cada capa del sistema.|



|Tácticas de Arquitectura asociadas al experimento|Descripción|
|-----|-----|
|Validación de Entrada|Todas las entradas de usuarios, especialmente credenciales, son validadas antes de ser procesadas. Esto ayuda a prevenir ataques como inyecciones de código y garantizar que solo datos válidos entren al sistema.|
|Cifrado de Datos|Protección de datos sensibles en tránsito (mediante HTTPS) y en almacenamiento (mediante cifrado en la base de datos), asegurando que la información no sea accesible para terceros no autorizados.|

### Listado de compones (Microservicios) Involucrados en el experimento
|Microservicio| Propósito y comportamiento esperado | Tecnología Asociada|
|----|----|----|
|CredentialsValidator| Responsable de verificar las credenciales de los usuarios, generar tokens JWT, y validar estos tokens en cada solicitud de recurso.|Lenguaje: Python Framework: Flask|
|GestorClientes|Procesa las solicitudes del cliente, asegurándose de que el usuario tenga permisos para realizar las acciones solicitadas. Valida los tokens JWT antes de acceder a los recursos.| Lenguaje: Python Framework: Flask|
|User Information Storage|Accede a los datos en la base de datos solo si el token JWT ha sido validado y el usuario tiene permisos adecuados.|MySQL , SQLite, Postgress|

