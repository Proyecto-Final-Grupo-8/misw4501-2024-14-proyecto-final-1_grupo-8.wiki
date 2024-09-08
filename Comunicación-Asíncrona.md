## Patron de Cola de Mensajes - Comunicación Asíncrona
Con el objetivo de beneficiar la comunicación entre los diferentes servicios y complementar la estrategia del uso de un API Getway, se diseña la arquitectura presentada en los diagramas siguiendo principios sólidos de diseño, como el desacoplamiento y la escalabilidad. La implementación de la comunicación asincrónica mediante colas es un patrón reconocido para mejorar la resiliencia y la capacidad de respuesta en sistemas distribuidos.

Este enfoque asegura que ABCall puede manejar picos de carga, realizar operaciones críticas en segundo plano, y mejorar la experiencia del usuario al reducir la latencia percibida.

## Vista Funcional
![Proyecto Final-Page-1](https://github.com/user-attachments/assets/107e698d-4faf-4de7-b8d8-219292217152)

### Justificación:
* Enfoque de Consenso con el Componente Voting: El componente Voting revisa las respuestas de las tres instancias del servicio de facturación. Este es un claro enfoque de consenso (similar a técnicas utilizadas en sistemas distribuidos como el algoritmo Paxos o Raft) para asegurar que la decisión final sobre una solicitud sea correcta y consistente en todas las instancias.

* Garantía de consistencia fuerte: Al asegurar que las tres instancias procesan la misma solicitud y luego compararlas, el sistema garantiza que cualquier error en una instancia sea detectado rápidamente. Si las respuestas son idénticas, se confirma la corrección de los datos, pero si una instancia responde de manera diferente, se detecta inmediatamente la discrepancia.

* Protección contra errores silenciosos: Este enfoque previene que errores o fallos de software en una de las instancias puedan pasar desapercibidos. En lugar de confiar en una única instancia, el sistema requiere consenso, lo que asegura que no se utilice información incorrecta.

* Suspensión de la Instancia Defectuosa: Si el componente Voting detecta que una de las respuestas es incorrecta, esa instancia se suspende automáticamente y entra en un estado de mantenimiento.

* Aislamiento de fallos: Esta táctica asegura que las instancias defectuosas no continúen procesando solicitudes incorrectamente. El aislamiento de fallos es crucial para mantener la integridad del sistema y evitar que los errores se propaguen.

* Recuperación proactiva: Al poner la instancia en mantenimiento, el sistema puede trabajar en resolver el problema sin comprometer el flujo general de operaciones. Además, se puede emplear un sistema de monitorización automática que intente restaurar la instancia cuando esté lista, garantizando que el sistema vuelva a su capacidad completa lo antes posible.

* Redundancia sin Balanceo de Carga: En lugar de utilizar el balanceo de carga tradicional, donde diferentes instancias se encargan de solicitudes de manera individual, el enfoque aquí es que las tres instancias procesen todas las solicitudes. Aunque este enfoque tiene un mayor costo de procesamiento, es extremadamente robusto en términos de consistencia.

* Fiabilidad total: Este enfoque asegura que el sistema detecte cualquier error en tiempo real, lo cual es particularmente útil en sistemas que no pueden tolerar la inconsistencia o la corrupción de datos, como en el caso de la facturación.

* Detección de errores en paralelo: Todas las instancias están siempre activas, lo que permite una rápida detección de problemas y asegura que el sistema funcione correctamente incluso si hay fallos en una instancia.

* Resiliencia frente a fallos: Dado que las tres instancias están activas y procesan cada solicitud, el sistema es extremadamente resiliente frente a fallos. Si una instancia falla, las otras dos aún pueden confirmar la consistencia.
Mantenimiento proactivo: Al suspender automáticamente las instancias defectuosas, el sistema permite a los equipos de soporte intervenir antes de que un error afecte gravemente a las operaciones.


## Vista Despliegue
![Proyecto Final-Page-1 (1)](https://github.com/user-attachments/assets/7fe24003-e0c2-4b50-bdab-18d08b21834b)

### Justificación:

* Uso de Contenedores en la Nube: El uso de contenedores en la nube proporciona escalabilidad, flexibilidad y portabilidad. Al contener cada microservicio en un contenedor: 
  * Despliegue independiente: Cada microservicio puede ser desplegado, actualizado y escalado de forma independiente. Esto es crítico para un sistema distribuido como este, donde distintos servicios pueden tener diferentes necesidades de recursos.
  * Escalabilidad: Al estar desplegado en la nube, el sistema puede escalar fácilmente los servicios de acuerdo a la demanda. Esto es especialmente importante para manejar picos de solicitudes de facturación al final de mes.
  * Aislamiento: Los contenedores aseguran que los microservicios estén aislados, evitando conflictos entre ellos y permitiendo que diferentes versiones o configuraciones coexistan en el mismo entorno.

* Agrupación en Contenedores por Funcionalidad: La agrupación de los microservicios dentro de contenedores separados según su funcionalidad refuerza la modularidad y simplifica la administración de los recursos.

* Contenedor para gestorFacturacion: La agrupación de las tres instancias del servicio de facturación dentro de un único contenedor (sub-sistema) facilita la gestión centralizada de estas instancias. Aunque todas las instancias procesan la misma solicitud simultáneamente, agruparlas en un contenedor permite un manejo más eficiente de los recursos y facilita la sincronización interna.

* Contenedores específicos para otros microservicios: Los servicios como gestorClientes, gestorContrato, gestorComercial y gestorUsuarios están en un contenedor separado que agrupa las funcionalidades relacionadas con la gestión de los clientes y contratos. Esto permite una gestión eficiente y asegura que estos servicios no se vean afectados por el procesamiento intensivo de solicitudes de facturación.

* Servicio Receptor dentro del Contenedor de Facturación: El Receptor está ubicado en el mismo contenedor que los servicios de facturación, lo cual es una decisión lógica para centralizar la funcionalidad de facturación en un solo entorno.

* Comunicación eficiente: Al estar en el mismo contenedor, el Receptor puede comunicarse con las instancias de facturación con baja latencia, lo que mejora el rendimiento general del sistema.

* Mecanismo de consenso: Este diseño permite que el Receptor ejecute el componente Voting en tiempo real para validar las respuestas de las instancias de facturación y garantizar la consistencia, minimizando posibles retrasos.

* Comunicación a través de TCP/IP: La comunicación entre contenedores se realiza a través de TCP/IP, un protocolo confiable que garantiza la entrega correcta de los mensajes entre servicios.


## Vista de Información
![Proyecto Final-Page-1 (2)](https://github.com/user-attachments/assets/0490b294-4f7b-4ed9-8148-b67a50bae493)


# Pruebas de Arquitectura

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
| **Historia de arquitectura** |  |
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
| **API Gateway** | Actúa como punto de entrada principal, gestionando y enrutando las solicitudes a los microservicios correspondientes, asegurando que las solicitudes se encolen adecuadamente cuando sea necesario. | AWS, Flask |
| **ColaSolicitudes** | Gestiona la cola de solicitudes, asegurando que las operaciones se procesen de manera ordenada y sin pérdidas, incluso bajo alta carga. | AWS, Flask|
| **gestorIncidentes** | Procesa las solicitudes relacionadas con la creación, seguimiento y resolución de incidentes. Debe manejar correctamente las solicitudes encoladas y escalar en función de la carga. | Docker, Flask, AWS |
| **gestorFacturacion** | Gestiona las operaciones de facturación, asegurando la integridad de los cálculos y la generación de facturas en tiempo real o casi real. | Docker, Flask, AWS  |
| **gestorClientes** | Administra la información del cliente y maneja solicitudes de actualización o consulta de datos, garantizando que las operaciones se completen sin problemas, incluso cuando se procesan asincrónicamente. | Docker, Flask, AWS, Postgres |

