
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

## Vista Funcional
![Untitled (11)](https://github.com/user-attachments/assets/b3ae52b4-2897-4942-b3ab-06bf0e764010)

### Justificación de decisiones
* Uso de Microservicios: ABCall busca ofrecer servicios personalizados a diferentes tipos de clientes (Emprendedor, Empresario, Empresario Plus), cada uno con necesidades específicas. La arquitectura basada en microservicios permite dividir el sistema en componentes autónomos, cada uno responsable de una función particular, como gestión de incidentes, facturación, o telemercadeo. Esto facilita la personalización, escalabilidad y el manejo eficiente de las diferentes cargas de trabajo, como la gestión simultánea de llamadas entrantes, correos, y chatbots.

* API Gateway: Dado que ABCall necesita integrar múltiples canales de comunicación (teléfono, correo, app móvil, chatbot), un API Gateway centraliza y unifica el acceso a los microservicios, permitiendo una gestión coherente de la autenticación, autorización, y enrutamiento de solicitudes. Esto es crucial para mantener la integridad y consistencia de las interacciones entre los clientes y el sistema, además de facilitar la integración con APIs REST y GraphQL mencionadas en el proyecto.

* Desacoplamiento de Servicios: Al tener servicios desacoplados, cada microservicio puede escalar de manera independiente según la demanda específica de su funcionalidad. Esto es vital para ABCall, especialmente en situaciones de alta carga, como en la gestión de picos de llamadas o en el procesamiento de datos de incidentes en tiempo real.


![Untitled (15)](https://github.com/user-attachments/assets/db142a8b-09d9-4f2c-8d2d-9df0a656c9d1)
### Justificación de decisiones
* Patrón MVVM (Model-View-ViewModel): ABCall necesita una arquitectura que permita una clara separación de preocupaciones, especialmente dado que el sistema debe manejar una variedad de interfaces (móvil, web, chatbots) y una lógica de negocio compleja. El patrón MVVM permite que la lógica de negocio se gestione de manera centralizada en la capa ViewModel, facilitando la reutilización de código y la simplificación de las pruebas y el mantenimiento.

* Capa de Modelo: La capa de modelo gestiona los datos y la lógica de acceso a datos, incluyendo repositorios y DAOs, lo que es esencial para manejar el almacenamiento y la recuperación eficiente de los grandes volúmenes de datos que ABCall debe procesar, como las grabaciones de llamadas, correos electrónicos y datos de incidentes. Esto también facilita la implementación de modelos de analítica predictiva, una característica clave del plan Empresario Plus.

* Repositorio: Centralizar el acceso a los datos mediante un patrón de repositorio asegura que la lógica de negocio esté desacoplada de los detalles de almacenamiento de datos, lo que permite a ABCall evolucionar su infraestructura de datos (por ejemplo, cambiar la base de datos o la estructura de almacenamiento) sin afectar el resto del sistema.

## Vista Despliegue
![Untitled (12)](https://github.com/user-attachments/assets/779c23da-69b2-4b30-9842-c7361f36c705)
### Justificación de decisiones
* Uso de Contenedores: ABCall requiere una infraestructura que soporte la escalabilidad y alta disponibilidad, dado que el sistema debe estar disponible 24/7 y manejar grandes volúmenes de datos, incluidas grabaciones de llamadas almacenadas por 10 años. Desplegar los microservicios en contenedores facilita el escalado horizontal, la portabilidad entre entornos (desarrollo, prueba, producción) y asegura que cada microservicio se ejecute en un entorno aislado, minimizando las dependencias y conflictos.

* Despliegue en la Nube: La nube ofrece a ABCall la elasticidad necesaria para manejar fluctuaciones en la carga de trabajo, lo que es esencial dado que la empresa espera crecer un 15% anual en los próximos cinco años, especialmente en el segmento Empresario Plus. La nube también proporciona mecanismos para la alta disponibilidad y recuperación ante desastres, lo cual es crítico para mantener el servicio sin interrupciones.

* Comunicación TCP/IP entre Contenedores: Utilizar TCP/IP para la comunicación entre contenedores asegura una interoperabilidad estándar entre servicios, lo que facilita la integración de nuevos servicios y la comunicación eficiente entre los componentes distribuidos del sistema. Esto es clave para soportar la variedad de servicios ofrecidos, desde el manejo de PQRs hasta la implementación de IA y aprendizaje automático.


## Vista de Información
![Untitled (14)](https://github.com/user-attachments/assets/063faeb8-1a0b-4c49-9260-e70cc3bd4219)

### Justificación de decisiones
* Modelado de Entidades y Relaciones: ABCall maneja información compleja y diversa, desde clientes y contratos hasta incidentes y oportunidades de negocio. Un modelo de dominio bien estructurado refleja esta complejidad y asegura que todas las interacciones y reglas de negocio estén correctamente representadas y validadas. Esto es fundamental para garantizar la integridad de los datos y la coherencia en la gestión de incidentes, facturación, y análisis de clientes.

* Uso de UUIDs: Utilizar UUIDs como identificadores únicos para las entidades asegura que los datos se mantengan únicos y consistentes en todo el sistema distribuido, lo que es crucial en un entorno de microservicios y en la integración de múltiples sistemas y bases de datos, como los que ABCall utiliza para almacenar información crítica durante largos periodos.

* Normalización de Datos: La normalización de datos dentro del modelo de dominio facilita la integridad y eficiencia de las consultas, lo que es especialmente importante dado el volumen de datos y la necesidad de generar informes y tableros de control en tiempo real para los clientes.