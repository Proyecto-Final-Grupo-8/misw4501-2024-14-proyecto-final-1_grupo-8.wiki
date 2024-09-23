## Arquitectura General del sistema
> **Nota:** Este diseño de arquitectura es la base para la implementación de patrones y estrategias, que son detalladas en las otras secciones incluyendo, las hipótesis y planes de prueba.

### Estilo de Arquitectura: Microservicios
El estilo de arquitectura basado en microservicios ha sido elegido debido a varias razones clave:

* Escalabilidad:
Cada microservicio puede ser escalado de manera independiente según la demanda. Esto es esencial en un proyecto como ABCall, donde diferentes servicios (como gestorLlamadas, gestorCorreos, gestorFacturacion) pueden tener demandas variables en función de la carga de trabajo de los clientes.

* Desarrollo y Despliegue Independiente:
Los microservicios pueden ser desarrollados, desplegados y mantenidos de forma independiente, lo cual reduce el tiempo de inactividad y permite actualizaciones más ágiles. Esto es especialmente beneficioso para ABCall, donde la mejora continua y la adaptación rápida son fundamentales.

* Resiliencia:
En un entorno de microservicios, si uno de los servicios falla, los otros pueden continuar funcionando, lo que aumenta la resiliencia del sistema. Esto es vital para un sistema que maneja procesos críticos como la atención al cliente.

* Alineación con los Principios SOLID:
Los microservicios permiten aplicar principios de diseño SOLID, como la responsabilidad única (Single Responsibility Principle), al separar las funcionalidades en servicios independientes, lo que mejora la mantenibilidad y la claridad del sistema.

### Patrón de Arquitectura: API Gateway
El patrón de API Gateway se justifica en el contexto del diseño de la arquitectura por:

* Punto Central de Control:
El API Gateway actúa como un único punto de entrada para todas las solicitudes externas, simplificando el manejo de la autenticación, el enrutamiento, y la agregación de servicios. Esto reduce la complejidad en los clientes (appMovil, portalWeb) y mejora la seguridad del sistema.

* Gestión de la Comunicación:
El API Gateway centraliza la comunicación entre los clientes y los microservicios, permitiendo la implementación de políticas de comunicación como el balanceo de carga, el rate limiting y la gestión de circuit breakers, lo cual es crucial para mantener la estabilidad del sistema en ABCall.

* Simplificación del Cliente:
Al utilizar un API Gateway, se simplifican las llamadas desde los clientes (como la appMovil o el portalWeb), ya que no necesitan conocer la ubicación o el detalle de cada microservicio. Esto facilita la interacción con el sistema y mejora la experiencia del usuario.

* Adaptabilidad:
El API Gateway permite transformar las solicitudes y respuestas, adaptándolas a diferentes necesidades de los clientes, lo que ofrece flexibilidad para manejar múltiples versiones de APIs o realizar integraciones con otros sistemas de manera eficiente.


El sistema está diseñado para ser distribuido, con diferentes microservicios que se despliegan en contenedores separados, asegurando resiliencia y escalabilidad en entornos distribuidos. La arquitectura distribuida permite que los componentes del sistema se escalen y desplieguen de manera independiente en diferentes nodos, aumentando la flexibilidad y la capacidad de recuperación.

* Escalabilidad Horizontal: El sistema está diseñado para escalar horizontalmente, añadiendo más instancias de microservicios según la demanda. Esto asegura que pueda manejar grandes volúmenes de tráfico manteniendo un rendimiento óptimo. 

* Alta Disponibilidad: Al contar con múltiples instancias redundantes de cada microservicio, y con balanceadores de carga distribuyendo las solicitudes, se garantiza que el sistema mantenga alta disponibilidad, incluso en caso de fallos parciales. Esto asegura que los usuarios no experimenten interrupciones en el servicio, y que las solicitudes siempre sean atendidas, incluso si uno o varios servicios fallan.

* Resiliencia y Tolerancia a Fallos: La arquitectura emplea múltiples instancias de microservicios y balanceadores de carga, lo que garantiza que el sistema sea resiliente y capaz de manejar fallos parciales, redirigiendo solicitudes a instancias disponibles automáticamente.


![Proyecto Final-Page-2 (4)](https://github.com/user-attachments/assets/68da484a-5118-46e9-847f-602aed8838bd)

### Justificacion:
* Balanceadores de Carga (CargaLlamadas y CargaIncidentes): Los balanceadores son responsables de distribuir las solicitudes de llamadas e incidentes entre las instancias disponibles, evitando sobrecargas en cualquier microservicio. Esto garantiza que el sistema sea capaz de escalar horizontalmente y manejar picos de tráfico. Al distribuir las llamadas entre gestorLlamadas y los incidentes entre gestorIncidentes, el sistema optimiza la utilización de recursos y asegura una respuesta eficiente.

* Sistema Escalable (gestorLlamadas) Las instancias escalables como gestorLlamadas1 y gestorLlamadasN son fundamentales para gestionar grandes volúmenes de solicitudes de llamadas, adaptándose a la demanda. El uso de múltiples instancias permite que el sistema maneje más consultas simultáneas sin comprometer el rendimiento.

* API Gateway: El API Gateway actúa como punto de acceso centralizado para los clientes (portal web, app móvil) y asegura una gestión eficiente de las solicitudes. Centraliza las peticiones y las distribuye a los microservicios adecuados.Filtra, enruta y gestiona las solicitudes a los microservicios como gestorIncidentes, gestorFacturación, gestorContrato, y gestorUsuarios. También gestiona la autenticación a través del microservicio Autenticador.

* Base de Datos: La base de datos central almacena toda la información clave sobre los incidentes, facturación, contratos y usuarios. Al estar separada de los microservicios, permite un acceso rápido y eficiente a los datos por parte de cada componente.

* Componentes dentro del gestorUsuarios: La división en subcomponentes (gestorClientes, gestorAnalistas, gestorEmpresas) facilita la gestión eficiente de la información relacionada con distintos tipos de usuarios y empresas.Cada componente maneja un tipo específico de usuario, lo que mejora la modularidad del sistema y la facilidad de mantenimiento.

* Servicios de Autenticación: La autenticación es un aspecto crítico para garantizar la seguridad del sistema, asegurando que solo los usuarios autorizados puedan acceder a la información y realizar acciones.

* Interacción con Interfaces Externas (PortalWeb y AppMóvil): Los artefactos PortalWeb y AppMóvil son las interfaces que los usuarios finales utilizan para interactuar con el sistema. Estas interfaces están diseñadas para ser accesibles, intuitivas y permitir una integración fluida con los microservicios a través del API Gateway.