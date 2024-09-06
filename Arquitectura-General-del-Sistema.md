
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

> **Nota:** Este diseño de arquitectura es la base para la implementación de patrones y estrategias, que son detalladas en las otras secciones incluyendo, las hipótesis y planes de prueba.


## Vista Funcional
![Diagrama1](https://github.com/user-attachments/assets/79a15ded-bbb4-4d26-bd68-2b259a301b67)

### Justificación de decisiones
* La decisión de dividir las funcionalidades del sistema en microservicios permite escalabilidad, resiliencia y un despliegue independiente de cada componente. ABCall maneja servicios críticos, como la gestión de llamadas, correos y facturación, lo que justifica la necesidad de microservicios independientes, donde cada uno se puede actualizar, mantener y escalar sin afectar al sistema global. Esto es especialmente útil para gestionar la carga de trabajo variable en componentes como "gestorLlamadas" y "gestorCorreos".

* Uso de un API Gateway El API Gateway centraliza todas las comunicaciones entre los artefactos frontales (app móvil y portal web) y los microservicios en el backend. Esta decisión arquitectónica tiene los siguientes beneficios:

  * Seguridad y control: El API Gateway gestiona la autenticación y autorización, asegurando que solo los usuarios autorizados accedan a los microservicios.
  * Simplificación del cliente: Los usuarios (app móvil y portal web) interactúan con un único punto de entrada, sin necesidad de conocer la ubicación o estructura de los microservicios, lo que simplifica las llamadas desde las interfaces y optimiza el tráfico.

  * Balanceo de carga y manejo de tráfico: Permite distribuir las solicitudes de manera eficiente entre los diferentes microservicios y puede manejar situaciones de alta concurrencia.


* Desacoplamiento de servicios por dominios de negocio: Los microservicios están diseñados y desacoplados en función de dominios específicos del negocio, lo que sigue el principio de "separación de responsabilidades". Cada microservicio maneja una parte específica del negocio:

  * gestorLlamadas y gestorCorreos: Manejan la comunicación entrante de diferentes canales, permitiendo la atención a solicitudes y PQRs de clientes de manera eficiente.
  * gestorIncidentes: Centraliza la gestión de incidentes, recibiendo inputs tanto de llamadas como correos y gestionando su ciclo de vida. Esto asegura que las operaciones críticas se mantengan separadas y especializadas.
  * gestorMensajes y gestorAnalistas: Los mensajes automatizados y los analistas que gestionan los incidentes cuentan con servicios separados, lo que permite que cada uno opere y se optimice de manera independiente.
  * gestorFacturación: Se encarga exclusivamente de la facturación, permitiendo que las transacciones financieras estén claramente separadas de la lógica de negocio relacionada con la gestión de clientes y la resolución de incidentes.
  * gestorContrato y gestorClientes: Son responsables de la administración de los contratos y clientes, respectivamente, manteniendo un modelo de datos claramente segmentado.

El desacoplamiento facilita la flexibilidad y la evolución del sistema, permitiendo a ABCall agregar o modificar servicios sin afectar el sistema completo.

* Uso de colas: El servicio ColaSolicitudes actúa como un boker que gestiona las solicitudes entrantes y las distribuye entre los microservicios correspondientes (como gestorIncidentes, gestorAnalistas y gestorFacturación). Las colas proporcionan:
  * Tolerancia a fallos y resiliencia: Si un servicio está temporalmente inactivo o saturado, las solicitudes se encolan y se procesan cuando el servicio esté disponible. Esto evita la pérdida de datos o fallos en la experiencia del usuario.
  * Procesamiento asíncrono: Algunas operaciones, como la creación de incidentes o la facturación, pueden manejarse de manera asíncrona. Las colas permiten que estas operaciones no bloqueen el flujo del sistema, mejorando el rendimiento.
  * Escalabilidad: Las colas permiten que el sistema maneje picos de tráfico, distribuyendo las solicitudes a lo largo del tiempo y evitando la sobrecarga de los microservicios.

* Uso de artefactos independientes para app móvil y portal web: El sistema distingue entre las interfaces de usuario, representadas como artefactos separados: appMóvil y portalWeb. Esta separación asegura que:
  * Independencia de plataforma: Las interacciones desde la app móvil y el portal web están desacopladas, permitiendo diferentes tecnologías o versiones de cliente sin afectar el backend.
  * Experiencia de usuario específica: Cada interfaz está optimizada para el tipo de dispositivo en el que corre, ya sea una aplicación móvil o un sitio web, mejorando la usabilidad y experiencia del cliente.

## Vista Despliegue
![Diagrama2](https://github.com/user-attachments/assets/86430706-0f36-4661-8d3f-2038fd6a2a78)

### Justificación de decisiones
* Microservicios distribuidos en contenedores: El uso de microservicios y su despliegue en contenedores proporciona una infraestructura flexible, escalable y fácil de gestionar. Cada contenedor encapsula un servicio independiente, lo que permite:

  * Escalabilidad: Cada servicio puede escalarse de manera independiente según las demandas del sistema. Por ejemplo, servicios como "gestorLlamadas" o "gestorCorreos" pueden tener más réplicas si la carga de trabajo lo requiere, mientras que otros servicios pueden permanecer en menor escala.

  * Aislamiento: Los contenedores proporcionan un entorno aislado para cada servicio, lo que minimiza el impacto de errores o fallos en un servicio sobre el resto del sistema.

  * Facilidad de despliegue y actualización: Los contenedores permiten realizar actualizaciones y despliegues más rápidos y eficientes, sin afectar a otros componentes del sistema. Esto es particularmente importante en un entorno en el que las actualizaciones deben ser continuas.

* Uso de la nube para los microservicios:  Se sugiere que los servicios se despliegan en la nube, lo cual es ideal para garantizar la disponibilidad y escalabilidad del sistema. Algunos beneficios clave de esta decisión incluyen:

  * Elasticidad: La infraestructura en la nube permite que los recursos se ajusten dinámicamente a las necesidades del sistema.
  * Disponibilidad global: Al estar en la nube, los servicios pueden desplegarse en múltiples regiones geográficas, mejorando la latencia y proporcionando alta disponibilidad para los clientes de diferentes zonas.
  * Reducción de costos: Los servicios en la nube permiten pagar por los recursos utilizados, lo que ofrece flexibilidad para adaptarse a las cargas de trabajo sin incurrir en grandes costos fijos.

* Despliegue de los microservicios en contenedores específicos: Cada servicio está desplegado en su propio contenedor, como se ve en la estructura modular del diagrama. Los microservicios dentro de cada contenedor gestionan funcionalidades específicas del negocio, 

 * Se justifica su despliegue en contenedores separados para que las colas y el procesamiento de incidentes puedan gestionarse de forma independiente, permitiendo una mayor tolerancia a fallos y un manejo eficiente de la carga asíncrona.

* Uso de TCP/IP para la comunicación
  El uso de TCP/IP como protocolo de comunicación entre contenedores garantiza una comunicación eficiente y confiable entre los servicios distribuidos en la nube. 

  * TCP/IP es adecuado para garantizar que los datos se transmiten de manera confiable entre los servicios, asegurando que las transacciones críticas (como las relacionadas con facturación o incidentes) se completen con éxito.

  * TCP/IP es un estándar ampliamente soportado, lo que facilita la integración de los servicios tanto dentro del entorno de ABCall como con sistemas externos.

## Vista de Información
![Diagrama3](https://github.com/user-attachments/assets/76c70e86-e2d8-4059-92b6-f6af6c4e1bd5)

### Justificación de decisiones

* El API Gateway actúa como el punto de entrada principal para todas las solicitudes desde la aplicación móvil (appMovil) y el portal web (portalWeb). Esto simplifica la gestión de la comunicación entre los clientes (usuarios finales) y los microservicios internos, garantizando un control centralizado de la autenticación, autorización y enrutamiento de solicitudes.

* En el contexto del proyecto ABCall, que necesita manejar múltiples canales de comunicación y soportar la interacción con diversos servicios (gestión de usuarios, incidentes, facturación, etc.), el API Gateway facilita una integración uniforme y reduce la complejidad del front-end.

* El diagrama muestra una clara separación de responsabilidades a través de microservicios especializados (gestorLlamadas, gestorIncidentes, gestorFacturacion, etc.). Cada microservicio maneja una parte específica de la funcionalidad, lo que permite a ABCall escalar, mantener y desplegar cada servicio de manera independiente.

* Esta descomposición es esencial para cumplir con los requisitos de ABCall de ofrecer servicios personalizados y escalables a sus clientes, como los planes Empresario y Empresario Plus. Por ejemplo, el gestorFacturacion puede gestionar procesos de facturación automática, mientras que gestorIncidentes se encarga de registrar y seguir incidentes en múltiples canales.

* La independencia de los microservicios también permite que ABCall integre nuevas tecnologías y funcionalidades, como el aprendizaje automático y la IA en Empresario Plus, sin afectar a otros servicios.

* El motorBusqueda actúa como un servicio centralizado que permite a otros microservicios, como gestorIncidentes, realizar búsquedas rápidas y eficientes. Esto es crucial para ABCall, ya que el sistema necesita manejar consultas complejas, como la búsqueda de incidentes similares en una base de conocimientos, para resolver problemas de manera ágil.

* La conexión directa entre gestorIncidentes y gestorAnalistas permite un manejo eficiente de la escalación de incidentes, alineándose con la necesidad de ABCall de ofrecer un sistema robusto que soporte la resolución automatizada y manual de incidentes.