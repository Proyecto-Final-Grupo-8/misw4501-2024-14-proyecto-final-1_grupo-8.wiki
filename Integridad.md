La estrategia se basa en garantizar la consistencia fuerte y la resiliencia del sistema de facturación distribuido, manejando solicitudes simultáneas y asegurando que las respuestas sean validadas y consistentes. Se enfoca en la tolerancia a fallos, donde las instancias defectuosas se suspenden y recuperan automáticamente sin afectar el procesamiento general del sistema. 

Patrón de Arquitectura: El patrón clave es el de votacion mediante el uso del componente Voting, donde las tres instancias del servicio de facturación procesan la misma solicitud y el sistema valida la consistencia de los resultados. Además, se utiliza el patrón de Failover Activo para suspender automáticamente las instancias defectuosas y permitir que las demás continúen operando.

El estilo de arquitectura adoptado es Microservicios desplegados en contenedores en la nube. Cada microservicio está aislado en su propio contenedor, permitiendo la escalabilidad independiente y despliegue flexible. Se utilizan contenedores para orquestar los servicios, garantizando modularidad y resiliencia en un entorno distribuido.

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
| **Título del Experimento** | Validación de la Consistencia y Recuperación Automática en el Sistema de Facturación Distribuido de ABCall |
| **Propósito del experimento** | Evaluar la capacidad del sistema para mantener la consistencia y la resiliencia bajo alta carga, al procesar las solicitudes de facturación de manera simultánea en las tres instancias de facturación. Se busca determinar si el componente de **Voting** asegura la consistencia de los resultados y si las instancias defectuosas son suspendidas y recuperadas correctamente. |
| **Resultados Esperados** | Se espera que las tres instancias de facturación procesen las solicitudes de manera consistente, y que el componente de **Voting** suspenda automáticamente cualquier instancia defectuosa para evitar datos corruptos. Además, se espera que el sistema continúe operando de manera correcta y se recupere sin interrupciones significativas. |
| **Recursos Requeridos** | Infraestructura en la nube para desplegar contenedores (Kubernetes o Docker Swarm), herramientas de monitoreo como Prometheus y Grafana, simuladores de carga como Gatling o JMeter, y acceso a los logs de los microservicios para evaluar la consistencia de los resultados y la gestión de fallos. |
| **Elementos de Arquitectura Involucrados** | Sub-sistema de gestorFacturación (incluyendo las tres instancias y el componente Receptor con Voting), API Gateway, Cola de Solicitudes, microservicios de gestorClientes, gestorContrato y gestorComercial. |
| **Esfuerzo Estimado** | 3 semanas, incluyendo la configuración del entorno, desarrollo de las pruebas de carga, simulación de fallos y análisis de la recuperación automática. |

---

| Item | Descripción |
|-----|-----|
| **Punto de sensibilidad** | La capacidad del sistema para asegurar la consistencia en los resultados de las tres instancias de facturación bajo carga pesada y manejar la suspensión y recuperación automática de instancias defectuosas. |
| **Historia de arquitectura** | Como Arquitecto del sistema de facturación, cuando se genera una facturación a fin de mes, dado que la operación es normal, quiero que el sistema genere la facturación sin pérdida de datos para garantizar la consistencia al 100% y sin corrupción de la información. Esto debe suceder con consistencia total sin pérdida de información. |
| **Nivel de incertidumbre** | Medio-Alto. Aunque la arquitectura en paralelo es robusta, el componente **Voting** y la gestión de suspensión y recuperación de instancias aún no han sido probados bajo una carga significativa o en un entorno de producción. |

---

| Patrones de Arquitectura Asociados al Experimento | Descripción |
|-----|-----|
| **Patrón de Consenso (Voting)** | Asegura que el sistema tome decisiones consistentes al comparar los resultados de varias instancias de facturación y suspender aquellas que generen respuestas incorrectas, manteniendo así la integridad de los datos. |
| **Failover Activo** | Garantiza que las instancias de facturación defectuosas se suspendan automáticamente y entren en mantenimiento, mientras que las otras continúan operando sin interrupciones. |
| **Escalado Horizontal** | Aumenta la capacidad de procesamiento del sistema mediante la adición de instancias redundantes de los microservicios de facturación, lo que asegura que el sistema pueda manejar una mayor carga sin pérdida de rendimiento o consistencia. |

---

| Tácticas de Arquitectura asociadas al experimento | Descripción |
|-----|-----|
| **Gestión de fallos y recuperación automática** | Implementar y verificar que las instancias defectuosas se suspendan automáticamente al fallar el consenso, y que se puedan recuperar sin intervención manual, manteniendo la operatividad del sistema. |
| **Validación y verificación de resultados (Voting)** | Verificar que el componente **Voting** compare los resultados de las tres instancias de facturación y suspenda cualquier instancia que devuelva resultados inconsistentes, garantizando la consistencia total. |
| **Monitoreo continuo** | Configurar sistemas de monitoreo para verificar el estado de las instancias de facturación, alertar sobre cualquier fallo y medir la velocidad de recuperación automática. |

---

### Listado de componentes (Microservicios) Involucrados en el experimento

| Microservicio | Propósito y comportamiento esperado | Tecnología Asociada |
|----|----|----|
| **API Gateway** | Gestiona las solicitudes entrantes, las enruta hacia el servicio de Receptor y asegura que las respuestas se manejen de manera correcta. | AWS, Flask |
| **ColaSolicitudes** | Organiza las solicitudes para su procesamiento asíncrono, asegurando que las operaciones de facturación se procesen sin sobrecargar los microservicios. | RabbitMQ, Kafka |
| **Receptor** | Recibe las solicitudes de facturación, las envía a las tres instancias de facturación y ejecuta el proceso de votación para asegurar la consistencia de los resultados. | Docker, Python |
| **gestorFacturacion1, gestorFacturacion2, gestorFacturacion3** | Procesan las solicitudes de facturación de manera simultánea, devolviendo resultados que son validados por el componente de Voting. Las instancias defectuosas se suspenden automáticamente. | Flask, Docker, PostgreSQL |
| **gestorClientes** | Proporciona los datos del cliente requeridos para el proceso de facturación, asegurando que las solicitudes se completen sin problemas. | Flask, PostgreSQL |

### Listado de Contenedores

| Conector | Comportamiento deseado en el experimento | Tecnología Asociada |
|----------|-----------------------------------------|---------------------|
| **API Gateway** | Centraliza las solicitudes entrantes, enrutándolas a los microservicios apropiados y manejando el encolamiento cuando sea necesario | Flask, AWS |
| **Cola de Solicitudes** | Almacena solicitudes de manera asíncrona, asegurando que se procesen en orden y sin sobrecarga para los microservicios | AWS|
| **Receptor** | Distribuye las solicitudes de facturación entre las tres instancias y coordina el proceso de votación para garantizar la consistencia de los resultados | Flask, Docker |
| **gestorFacturación 1, 2, 3** | Procesan las solicitudes de facturación simultáneamente, devolviendo resultados que son comparados para asegurar la integridad | Flask, Docker |
| **gestorClientes, gestorContrato, gestorUsuarios, gestorComercial** | Microservicios que gestionan datos relacionados con clientes, contratos y operaciones comerciales, proporcionando información requerida para el proceso de facturación | Flask, PostgreSQL, Docker |

---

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
| David Salamanca | Configuración de entornos y contenedores Docker para despliegue de los microservicios | 6 |
| Julio Cardenas  | Desarrollo de scripts de prueba de carga utilizando JMeter | 5 |
| Julio Cardenas  | Configuración del sistema de monitoreo con AWS| 4 |
| Diego Correa | Implementación del componente Voting en el servicio Receptor para validar la consistencia | 8 |
| David Salamanca | Pruebas de recuperación automática de instancias defectuosas y failover | 5 |
| Daniela Baez | Análisis de resultados y ajustes en la arquitectura según el comportamiento bajo carga | 5 |
| Daniela Baez | Documentación del experimento y conclusiones | 4 |

