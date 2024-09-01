## Patron de Cola de Mensajes - Comunicación Asíncrona
Con el objetivo de beneficiar la comunicación entre los diferentes servicios y complementar la estrategia del uso de un API Getway, se diseña la arquitectura presentada en los diagramas siguiendo principios sólidos de diseño, como el desacoplamiento y la escalabilidad. La implementación de la comunicación asincrónica mediante colas es un patrón reconocido para mejorar la resiliencia y la capacidad de respuesta en sistemas distribuidos.

Este enfoque asegura que ABCall puede manejar picos de carga, realizar operaciones críticas en segundo plano, y mejorar la experiencia del usuario al reducir la latencia percibida.

## Vista Funcional
![E1](https://github.com/user-attachments/assets/f1d7835f-8a94-470f-9d5a-5a02b503d804)

### Justificación:
* ColaSolicitudes: La introducción de un servicio de cola de solicitudes nos ayuda para manejar la comunicación asincrónica. Este patrón permite desacoplar los microservicios, facilitando que las solicitudes sean gestionadas de manera eficiente y en orden, sin necesidad de que el emisor y receptor estén activos al mismo tiempo.

* Este patrón es especialmente útil en situaciones de alta demanda o cuando los microservicios tienen que procesar operaciones intensivas que no pueden ser resueltas inmediatamente. Para ABCall, esto asegura que las solicitudes de los usuarios, como la creación de incidentes o la verificación de facturación, sean manejadas de manera eficiente y sin sobrecargar el sistema.

## Vista Despliegue
![E2](https://github.com/user-attachments/assets/4d4c8b77-302f-4bd9-b695-436261395655)

### Justificación:
* El diagrama de despliegue muestra que ColaSolicitudes está desplegada en un contenedor separado en la nube. Esta separación es adecuada para asegurar que la cola pueda escalar independientemente y manejar un gran volumen de solicitudes sin impactar negativamente en los otros servicios.
 
* Además, el despliegue de cada microservicio en su propio contenedor asegura un alto grado de aislamiento y escalabilidad, lo cual es esencial para manejar la carga variable en un sistema como ABCall que maneja múltiples canales de comunicación.


## Vista de Información
![E3](https://github.com/user-attachments/assets/f4451f67-9b75-4ce2-a8b6-7ca5a05a5861)

### Justificación:
* Los servicios como gestorMensajes y gestorAnalistas están conectados a la cola, lo que les permite procesar las solicitudes de manera asíncrona. Esto es importante para ABCall, ya que permite manejar las notificaciones y análisis sin bloquear las operaciones principales, mejorando así la eficiencia y la capacidad de respuesta del sistema.

## Pruebas de Arquitectura

| Item | Descripción |
|---------|-----------|
| **Título del Experimento** | Validación de la Eficiencia y Escalabilidad de la Comunicación Asincrónica en ABCall utilizando Colas de Solicitudes |
| **Propósito del experimento** | Evaluar la capacidad del sistema ABCall para manejar grandes volúmenes de solicitudes y operaciones críticas en un entorno distribuido mediante la implementación de comunicación asincrónica con colas de solicitudes. Se busca determinar si esta arquitectura soporta el crecimiento esperado y mejora la eficiencia del sistema. |
| **Resultados Esperados** | Se espera que el sistema maneje eficientemente un aumento del 30% en la carga de trabajo sin degradación significativa en el rendimiento. Las solicitudes deberían ser encoladas y procesadas sin pérdida de datos, y los tiempos de respuesta de las operaciones críticas deberían mantenerse dentro de los SLAs definidos (por ejemplo, respuesta en menos de 2 segundos para solicitudes críticas). |
| **Recursos Requeridos** | Infraestructura de nube para despliegue de contenedores, herramientas de monitoreo de rendimiento (como Prometheus, Grafana), simuladores de carga (como JMeter), y acceso a los logs del sistema para análisis de errores y latencia. |
| **Elementos de Arquitectura Involucrados** | API Gateway, Cola de Solicitudes, Microservicios involucrados en la gestión de incidentes, facturación y clientes, infraestructura de contenedores, y bases de datos. |
| **Esfuerzo Estimado** | 2 semanas, incluyendo la configuración del entorno, desarrollo de los scripts de prueba, ejecución de las pruebas y análisis de resultados. |

---

| Item | Descripción |
|-----|-----|
| **Punto de sensibilidad** | La capacidad del sistema para manejar un incremento significativo en la carga de trabajo (número de solicitudes y operaciones concurrentes) sin degradación en los tiempos de respuesta o pérdida de datos. |
| **Historia de arquitectura** | Dado que ABCall espera un crecimiento anual del 15% y un aumento significativo en el uso de sus servicios de `Empresario Plus`, se decidió implementar un sistema de comunicación asincrónica basado en colas de solicitudes para manejar picos de carga y mejorar la eficiencia operativa. |
| **Nivel de incertidumbre** | Medio. Si bien la arquitectura de microservicios es sólida, la implementación de la cola de solicitudes y la escalabilidad de la infraestructura en la nube bajo alta carga presentan desafíos que deben ser validados. |

---

| Patrones de Arquitectura Asociados al Experimento | Descripción |
|-----|-----|
| **Cola de Mensajes (Message Queue)** | Permite el desacoplamiento de servicios y la gestión de operaciones asincrónicas, lo que mejora la resiliencia y escalabilidad del sistema al manejar grandes volúmenes de solicitudes sin sobrecargar los servicios backend. |
| **Circuit Breaker** | Evita que los fallos de un servicio se propaguen al resto del sistema al desactivar temporalmente las llamadas a servicios que están fallando. Esto es crucial en la validación de la resiliencia del sistema cuando se introducen patrones de comunicación asincrónica. |
| **Escalado Horizontal (Horizontal Scaling)** | Aumenta la capacidad del sistema mediante la adición de más instancias de microservicios en respuesta a la carga. Este patrón es fundamental para validar que el sistema puede manejar el crecimiento esperado en ABCall. |

---

| Tácticas de Arquitectura asociadas al experimento | Descripción |
|-----|-----|
| **Gestión de colas** | Implementar y probar la gestión eficiente de colas para asegurar que las solicitudes se procesen en orden y que el sistema pueda manejar reintentos y fallos sin pérdida de datos. |
| **Monitoreo y alertas** | Configurar sistemas de monitoreo y alertas para detectar cuellos de botella, tiempos de espera excesivos y fallos en el procesamiento de colas. Esto es crítico para mantener la operatividad y la calidad del servicio. |
| **Balanceo de carga** | Utilizar balanceadores de carga para distribuir equitativamente las solicitudes entre los servicios y evitar la saturación de un único punto. Esta táctica es esencial para garantizar la estabilidad bajo alta carga. |

---

### Listado de componentes (Microservicios) Involucrados en el experimento

| Microservicio | Propósito y comportamiento esperado | Tecnología Asociada |
|----|----|----|
| **API Gateway** | Actúa como punto de entrada principal, gestionando y enrutando las solicitudes a los microservicios correspondientes, asegurando que las solicitudes se encolen adecuadamente cuando sea necesario. | NGINX, Kong, o API Gateway de AWS |
| **ColaSolicitudes** | Gestiona la cola de solicitudes, asegurando que las operaciones se procesen de manera ordenada y sin pérdidas, incluso bajo alta carga. | RabbitMQ, Amazon SQS, Apache Kafka |
| **gestorIncidentes** | Procesa las solicitudes relacionadas con la creación, seguimiento y resolución de incidentes. Debe manejar correctamente las solicitudes encoladas y escalar en función de la carga. | Spring Boot (Java), Node.js, Docker |
| **gestorFacturacion** | Gestiona las operaciones de facturación, asegurando la integridad de los cálculos y la generación de facturas en tiempo real o casi real. | .NET Core, Docker, MySQL |
| **gestorClientes** | Administra la información del cliente y maneja solicitudes de actualización o consulta de datos, garantizando que las operaciones se completen sin problemas, incluso cuando se procesan asincrónicamente. | Spring Boot (Java), PostgreSQL, Docker |

