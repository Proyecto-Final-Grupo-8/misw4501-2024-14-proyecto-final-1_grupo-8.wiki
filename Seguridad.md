> **Nota:** Los diagramas presentados no muestran el total de los componentes, se enfocan en los elementos que se verian afectados o involucrados.

# Patron Autenticación y Autorización

Para garantizar la seguridad de los usuarios se deseo implemntar el patron Autenticación y Autorización con el objetivo de diferenciar cuales son los usuarios que estan permitidos. Este patrón garantiza que solo los usuarios autenticados puedan acceder al sistema. La autenticación confirma la identidad del usuario, lo cual es crucial para evitar accesos no autorizados. Sin una autenticación adecuada, cualquier usuario podría potencialmente acceder a recursos confidenciales.

## Vista Funcional

![Diagramas Arquitectura Proyecto Final (4)](https://github.com/user-attachments/assets/bd813d74-8045-4630-85b4-b11d6b02268a)


### Justificación:
* Validación de Entrada: Al tener un servicio que es el encargado de la autentica de los usuarios garantizamos que la táctica de microservicios sea diferenciada al.
El servicio de autenticación verifica las credenciales del usuario, genera un JWT y maneja la validación de tokens cuando los recursos son solicitados.

* Este patrón es especialmente útil en situaciones de alta demanda o cuando los microservicios tienen que procesar operaciones intensivas que no pueden ser resueltas inmediatamente. Para ABCall, esto asegura que las solicitudes de los usuarios, como la creación de incidentes o la verificación de facturación, sean manejadas de manera eficiente y sin sobrecargar el sistema.

## Vista Despliegue
![Diagramas Arquitectura Proyecto Final (2)](https://github.com/user-attachments/assets/f0205d5c-197d-47bb-a563-cba416c11248)



- El diagrama de despliegue muestra que el componente de validación está desplegada en la nube. Con esto se puede ver que el Gateway se comunica directamente con el componente de validación haciendo que no tenga comunicación directa con los demás componentes si estos no estan debidamente autorizados.

## Vista Información
![Diagramas Arquitectura Proyecto Final (3)](https://github.com/user-attachments/assets/e7c7a7b7-6917-49fd-a3a5-daead0cc1c08)



- El componente de validación asegura que que responde con los tokens correspondientes cuando las credenciales fueron suministrados y estas son validas. 
- El componente de validación 
- Este diagrama representa cómo se estructura el flujo de autenticación y autorización en un sistema basado en microservicios, asegurando que las solicitudes solo accedan a los recursos si están debidamente autenticadas y autorizadas.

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
|Autenticación y Autorización| Controla el acceso a los recursos a través de la verificación de identidad (autenticación) y la gestión de permisos (autorización). Utiliza JWT para autenticar usuarios y controlar el acceso a las diferentes microservicios de la aplicación.|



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


### Ficha Resumen de Tecnología

| Tecnología asociada con el experimento (Desarrollo, infraestructura, almacenamiento) | Justificación |
|----------------------------------------------------------|------------------------------------------------------|
| **Lenguajes de programación** | Python (Flask) | Se utiliza Python con Flask para el desarrollo de microservicios debido a su simplicidad y extensibilidad. |
| **Plataforma de despliegue** | Docker, Kubernetes, AWS | Permite la escalabilidad y la gestión eficiente de contenedores, lo que es crucial para probar la resiliencia y escalabilidad del sistema bajo carga. |
| **Bases de datos** | PostgreSQL | Base de datos relacional robusta y ampliamente usada para manejar datos estructurados de clientes, contratos y operaciones financieras. |
| **Herramientas de análisis** | AWS Console | Se usan para monitorear el rendimiento del sistema, como los tiempos de respuesta, el uso de recursos y la salud de los microservicios bajo carga. |
| **Librerías** | Celery, SQLAlchemy | Celery para gestionar las tareas asíncronas y SQLAlchemy para la interacción con las bases de datos. |
| **Frameworks de desarrollo** | Flask | Flask es el principal framework ligero para el desarrollo de los microservicios debido a su flexibilidad y compatibilidad con otros componentes del sistema. |

---

### Distribución de Actividades

| Integrante | Tareas a realizar | Esfuerzo Estimado (Horas) |
|--------|-------------------|----------------------------|
| Julio Cardenas| Creacion de microservicios y base de datos | 8 |
| David Salamanca  | Desarrollo de scripts de prueba de carga utilizando JMeter | 5 |
| Julio Cardenas  | Configurar despliegue en AWs con la imágenes de Docker de los microservicios | 4 |
| Diego Correa | Pruebas de validacion de informacion y disponibilidad de los servicios | 8 |
| Daniela Baez | Análisis de resultados y ajustes en la arquitectura según el comportamiento bajo carga | 5 |
| Daniela Baez | Documentación del experimento y conclusiones | 4 |
