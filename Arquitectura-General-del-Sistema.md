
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

<span style="color:red">Nota: Este diseño de arquitectura es la base para la implementación de patrones y estrategias, que son detalladas en las otras secciones incluyendo, las hipótesis y planes de prueba.</span>

## Vista Funcional
![Untitled (11)](https://github.com/user-attachments/assets/b3ae52b4-2897-4942-b3ab-06bf0e764010)

### Justificación de decisiones
* Uso de Microservicios: ABCall busca ofrecer servicios personalizados a diferentes tipos de clientes (Emprendedor, Empresario, Empresario Plus), cada uno con necesidades específicas. La arquitectura basada en microservicios permite dividir el sistema en componentes autónomos, cada uno responsable de una función particular, como gestión de incidentes, facturación, o telemercadeo. Esto facilita la personalización, escalabilidad y el manejo eficiente de las diferentes cargas de trabajo, como la gestión simultánea de llamadas entrantes, correos, y chatbots.

* API Gateway: Dado que ABCall necesita integrar múltiples canales de comunicación (teléfono, correo, app móvil, chatbot), un API Gateway centraliza y unifica el acceso a los microservicios, permitiendo una gestión coherente de la autenticación, autorización, y enrutamiento de solicitudes. Esto es crucial para mantener la integridad y consistencia de las interacciones entre los clientes y el sistema, además de facilitar la integración con APIs REST y GraphQL mencionadas en el proyecto.

* Desacoplamiento de Servicios: Al tener servicios desacoplados, cada microservicio puede escalar de manera independiente según la demanda específica de su funcionalidad. Esto es vital para ABCall, especialmente en situaciones de alta carga, como en la gestión de picos de llamadas o en el procesamiento de datos de incidentes en tiempo real.

## Vista Despliegue
![Untitled (12)](https://github.com/user-attachments/assets/779c23da-69b2-4b30-9842-c7361f36c705)
### Justificación de decisiones
* Uso de Contenedores: ABCall requiere una infraestructura que soporte la escalabilidad y alta disponibilidad, dado que el sistema debe estar disponible 24/7 y manejar grandes volúmenes de datos, incluidas grabaciones de llamadas almacenadas por 10 años. Desplegar los microservicios en contenedores facilita el escalado horizontal, la portabilidad entre entornos (desarrollo, prueba, producción) y asegura que cada microservicio se ejecute en un entorno aislado, minimizando las dependencias y conflictos.

* Despliegue en la Nube: La nube ofrece a ABCall la elasticidad necesaria para manejar fluctuaciones en la carga de trabajo, lo que es esencial dado que la empresa espera crecer un 15% anual en los próximos cinco años, especialmente en el segmento Empresario Plus. La nube también proporciona mecanismos para la alta disponibilidad y recuperación ante desastres, lo cual es crítico para mantener el servicio sin interrupciones.

* Comunicación TCP/IP entre Contenedores: Utilizar TCP/IP para la comunicación entre contenedores asegura una interoperabilidad estándar entre servicios, lo que facilita la integración de nuevos servicios y la comunicación eficiente entre los componentes distribuidos del sistema. Esto es clave para soportar la variedad de servicios ofrecidos, desde el manejo de PQRs hasta la implementación de IA y aprendizaje automático.


## Vista de Información
![Untitled (12)](https://github.com/user-attachments/assets/7608ca4e-086c-4207-b08c-0b3b88e3400b)

### Justificación de decisiones

* El API Gateway actúa como el punto de entrada principal para todas las solicitudes desde la aplicación móvil (appMovil) y el portal web (portalWeb). Esto simplifica la gestión de la comunicación entre los clientes (usuarios finales) y los microservicios internos, garantizando un control centralizado de la autenticación, autorización y enrutamiento de solicitudes.

* En el contexto del proyecto ABCall, que necesita manejar múltiples canales de comunicación y soportar la interacción con diversos servicios (gestión de usuarios, incidentes, facturación, etc.), el API Gateway facilita una integración uniforme y reduce la complejidad del front-end.

* El diagrama muestra una clara separación de responsabilidades a través de microservicios especializados (gestorLlamadas, gestorIncidentes, gestorFacturacion, etc.). Cada microservicio maneja una parte específica de la funcionalidad, lo que permite a ABCall escalar, mantener y desplegar cada servicio de manera independiente.

* Esta descomposición es esencial para cumplir con los requisitos de ABCall de ofrecer servicios personalizados y escalables a sus clientes, como los planes Empresario y Empresario Plus. Por ejemplo, el gestorFacturacion puede gestionar procesos de facturación automática, mientras que gestorIncidentes se encarga de registrar y seguir incidentes en múltiples canales.

* La independencia de los microservicios también permite que ABCall integre nuevas tecnologías y funcionalidades, como el aprendizaje automático y la IA en Empresario Plus, sin afectar a otros servicios.

* El motorBusqueda actúa como un servicio centralizado que permite a otros microservicios, como gestorIncidentes, realizar búsquedas rápidas y eficientes. Esto es crucial para ABCall, ya que el sistema necesita manejar consultas complejas, como la búsqueda de incidentes similares en una base de conocimientos, para resolver problemas de manera ágil.

* La conexión directa entre gestorIncidentes y gestorAnalistas permite un manejo eficiente de la escalación de incidentes, alineándose con la necesidad de ABCall de ofrecer un sistema robusto que soporte la resolución automatizada y manual de incidentes.