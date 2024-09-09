> **Nota:** Los diagramas presentados no muestran el total de los componentes, se enfocan en los elementos que se verian afectados o involucrados.

## Patron de Monitor 
La estrategia del experimento se basa en garantizar la alta disponibilidad y la recuperación automática del servicio de gestión de incidentes, enfocándose en la capacidad del sistema para redirigir solicitudes automáticamente en caso de fallos, asegurando que los usuarios no experimenten interrupciones en el servicio. El objetivo es mantener la resiliencia del sistema al distribuir las solicitudes entre instancias redundantes y asegurar que, en caso de falla, las solicitudes sean redirigidas en menos de 1 minuto.

## Vista Funcional
![Proyecto Final-Page-1 (3)](https://github.com/user-attachments/assets/9581d044-df88-43fe-ab41-280704f2d8eb)

### Justificación:
El diagrama funcional muestra una arquitectura orientada a la alta disponibilidad del sistema en caso de fallos en el Gestor de Incidentes, utilizando balanceo de carga y redirección automática de solicitudes. Esta vista funcional está alineada con la historia de usuario que requiere que el sistema redirija automáticamente las solicitudes cuando no se registra una confirmación del servicio Gestor de Incidentes, manteniendo la disponibilidad con un tiempo de recuperación menor o igual a 1 minuto.

* API Gateway como punto de entrada:
El API Gateway actúa como el punto de acceso principal para las solicitudes provenientes de los usuarios a través de la appMóvil y portalWeb. En este diseño, el API Gateway recibe todas las solicitudes y las dirige a los microservicios correspondientes, como el Gestor de Incidentes.
Este diseño asegura que el API Gateway pueda gestionar eficazmente el flujo de solicitudes sin sobrecargar ningún componente, permitiendo una distribución óptima de las peticiones entre los microservicios.

* Cola de Incidentes para manejar solicitudes:
La Cola de Incidentes permite que las solicitudes se mantengan en cola mientras se procesan por el Gestor de Incidentes. Esto asegura que las solicitudes de los usuarios no se pierdan si el microservicio está temporalmente ocupado o en proceso de recuperación.
Este enfoque es clave para garantizar que, incluso si un servicio tarda más en responder o se recupera de un fallo, las solicitudes se almacenen temporalmente y se procesen una vez que el sistema esté disponible.

* Monitor y Balanceador de Carga para la Detección de Fallos:
El Monitor está conectado al Balanceador de Carga y al Gestor de Incidentes para realizar chequeos de salud constantes. En caso de que el Monitor detecte que una instancia del Gestor de Incidentes ha fallado o no está respondiendo, envía la señal al Balanceador de Carga para redirigir las solicitudes a una instancia disponible.
El Balanceador de Carga distribuye automáticamente las solicitudes entrantes entre las tres instancias del Gestor de Incidentes (1, 2 y 3). Este mecanismo asegura que las solicitudes puedan ser manejadas por otra instancia de respaldo si alguna de las instancias falla, manteniendo la continuidad del servicio.
Este patrón es fundamental para cumplir con el requerimiento de recuperación automática en menos de 1 minuto, ya que el sistema detecta el fallo de inmediato y redirige las solicitudes sin intervención manual.

* Redundancia de Instancias del Gestor de Incidentes:
El diagrama muestra tres instancias del Gestor de Incidentes. Esta redundancia es esencial para garantizar la alta disponibilidad del servicio. En caso de que una instancia no esté disponible o no responda en tiempo, el Balanceador de Carga redistribuye las solicitudes automáticamente a una de las instancias funcionales restantes.
Esto asegura que el sistema pueda seguir procesando solicitudes sin interrupciones significativas, cumpliendo con el tiempo de recuperación requerido.

## Vista Despliegue
![Proyecto Final-Page-1 (4)](https://github.com/user-attachments/assets/ec603b20-ccc0-4c7b-9a56-ecc06d97ad36)


### Justificación:
El diagrama de despliegue refleja una arquitectura distribuida en la nube diseñada para garantizar alta disponibilidad y escalabilidad. La infraestructura utiliza contenedores para aislar y administrar cada microservicio de forma independiente, garantizando una recuperación rápida y una distribución eficiente de la carga en caso de fallos.
* Despliegue en la nube con contenedores:
Todos los microservicios críticos, como GestorIncidentes, GestorLlamadas, API Gateway, y otros, están desplegados en contenedores independientes dentro de una infraestructura en la nube. Este enfoque garantiza que los servicios puedan operar de manera independiente y escalar automáticamente según la demanda.
Al usar contenedores, cada servicio se aísla del resto, permitiendo que los fallos o problemas en un microservicio no afecten el funcionamiento general del sistema.

* Monitor y Balanceador de Carga:
El componente de Monitor está ubicado en su propio contenedor y está diseñado para realizar chequeos de salud constantes sobre los microservicios clave, como GestorIncidentes. En caso de fallo, el Monitor notifica al Balanceador de Carga para redirigir las solicitudes a las instancias disponibles de manera automática, cumpliendo con los requisitos de recuperación rápida (menos de 1 minuto).
El Balanceador de Carga distribuye las solicitudes de manera eficiente entre las tres instancias del GestorIncidentes. Esta redundancia asegura que, en caso de que una instancia falle, las otras puedan asumir la carga sin interrupciones.

* Redundancia de Microservicios:
El GestorIncidentes está desplegado en tres contenedores diferentes (GestorIncidentes 1, GestorIncidentes 2, GestorIncidentes 3). Este enfoque garantiza una alta disponibilidad, ya que si una instancia falla, las demás pueden continuar operando y procesando las solicitudes redirigidas por el Balanceador de Carga.
Este nivel de redundancia es crucial para asegurar que el sistema cumpla con el objetivo de recuperación automática y minimice el impacto de los fallos en los usuarios finales.

* Cola de Incidentes:
La Cola de Incidentes también está desplegada en un contenedor independiente y es fundamental para gestionar las solicitudes de manera asincrónica. Esto permite que las solicitudes se procesen de manera ordenada y eficiente, incluso si algún microservicio está temporalmente sobrecargado o en recuperación.
La Cola de Incidentes almacena temporalmente las solicitudes hasta que los servicios estén listos para procesarlas, asegurando que ninguna solicitud se pierda.

## Vista de Información
![Experimento](https://github.com/user-attachments/assets/3e238533-2ddf-434b-b93b-e76071e6ed20)

### Justificación:
El diagrama de información refleja cómo se manejan y distribuyen las solicitudes e incidentes dentro del sistema de ABCall. La arquitectura está diseñada para garantizar que las solicitudes de los usuarios sean procesadas de manera eficiente, incluso en situaciones de alta carga o cuando uno de los microservicios críticos, como el Gestor de Incidentes, experimenta fallos. La ColaSolicitudes y el Monitor juegan un papel clave en la gestión y control de las solicitudes, asegurando la disponibilidad y la recuperación rápida en caso de fallos.

* API Gateway como punto central para solicitudes:
El API Gateway es el punto de entrada que recibe todas las solicitudes provenientes de appMóvil y portalWeb. Se encarga de gestionar y distribuir las solicitudes de incidentes hacia los servicios correspondientes, como el Gestor de Incidentes.
El uso del API Gateway asegura que todas las solicitudes de los usuarios sean procesadas de manera centralizada y eficiente, permitiendo que el sistema maneje múltiples tipos de solicitudes, como reportes de incidentes, consultas y actualizaciones de estado.

* Gestión de Incidentes con ColaSolicitudes:
La ColaSolicitudes actúa como un intermediario entre el API Gateway y el Gestor de Incidentes. Recibe las solicitudes de incidentes y las coloca en una cola para su procesamiento, lo que garantiza que no se pierda ninguna solicitud, incluso si uno de los microservicios de gestión de incidentes está temporalmente fuera de servicio o sobrecargado.
Este enfoque desacoplado es clave para mantener la integridad de las solicitudes en situaciones de alta demanda o fallos temporales, asegurando que el sistema pueda recuperarse sin perder ninguna solicitud.

* Monitorización y Redundancia con el Monitor:
El Monitor realiza un seguimiento constante de los microservicios críticos, como las tres instancias del Gestor de Incidentes. En caso de que una instancia del Gestor de Incidentes falle, el Monitor detecta la falla y garantiza que la solicitud se redirija a una de las instancias disponibles.
El Monitor trabaja en conjunto con la ColaSolicitudes para asegurar que todas las solicitudes sean gestionadas de manera oportuna, evitando tiempos muertos prolongados o pérdidas de datos.

* Redundancia del Gestor de Incidentes:
El Gestor de Incidentes está representado por tres instancias separadas (GestorIncidentes 1, GestorIncidentes 2, GestorIncidentes 3). Esta redundancia es fundamental para garantizar la alta disponibilidad del sistema. Si una instancia deja de responder, el sistema redirige las solicitudes automáticamente a las instancias funcionales, minimizando el impacto en los usuarios.
Esta arquitectura asegura que el sistema mantenga la capacidad de procesar solicitudes incluso en momentos en que uno de los microservicios principales esté inactivo.

* Procesamiento de Incidentes:
Servicios auxiliares como el Gestor de Llamadas y el Gestor de Correos interactúan con la ColaSolicitudes para gestionar las solicitudes de incidentes que llegan a través de diferentes medios, como llamadas telefónicas y correos electrónicos.
Estos servicios garantizan que los incidentes puedan ser registrados a través de múltiples canales, proporcionando flexibilidad y mejorando la accesibilidad para los usuarios.

## Pruebas de Arquitectura

| Item | Descripción |
|---------|-----------|
| **Título del Experimento** |Validación de Redirección Automática de Solicitudes en caso de Fallo del Gestor de Incidentes|
| **Propósito del experimento** |Validar que el sistema puede redirigir automáticamente las solicitudes al Gestor de Incidentes a otra instancia disponible cuando ocurre un fallo, con un tiempo de recuperación menor a 1 minuto, manteniendo la alta disponibilidad del servicio.|
| **Resultados Esperados** |Se espera que el API Gateway redirija las solicitudes automáticamente a otra instancia del Gestor de Incidentes en menos de 1 minuto tras el fallo, sin pérdida de datos o interrupción visible para los usuarios.|
| **Recursos Requeridos** |Herramientas de monitorización, entornos en la nube (AWS, contenedores), scripts de simulación de fallos, equipo técnico para implementar pruebas y monitorizar los resultados|
| **Elementos de Arquitectura Involucrados** |API Gateway, ColaSolicitudes, Monitor, Balanceador de Carga, Gestor de Incidentes (3 instancias)|
| **Esfuerzo Estimado** | 2 semanas, incluyendo la configuración del entorno, desarrollo de los scripts de prueba, ejecución de las pruebas y análisis de resultados. |

---

| Item | Descripción |
|-----|-----|
| **Punto de sensibilidad** |El tiempo de respuesta del Monitor para detectar el fallo del Gestor de Incidentes y la capacidad del Balanceador de Carga para redirigir las solicitudes a otra instancia en menos de 1 minuto.|
| **Historia de arquitectura** | HA005: Como Arquitecto del servicio API Gateway, cuando el API no registra la confirmación del Gestor de Incidentes, dado que ocurre un fallo en el microservicio, quiero que el sistema redirija automáticamente las solicitudes a otra instancia para mantener la disponibilidad del servicio. Esto debe suceder con un tiempo de recuperación menor o igual a 1 minuto. |
| **Nivel de incertidumbre** |Medio: Existe incertidumbre en la capacidad de redirigir las solicitudes a otra instancia del Gestor de Incidentes dentro del límite de tiempo de 1 minuto en situaciones de alta carga o múltiples fallos.|

---

| Patrones de Arquitectura Asociados al Experimento | Descripción |
|-----|-----|
| **Detección de Fallas Monitor** |El patrón de Monitor supervisa continuamente los microservicios críticos, como el Gestor de Incidentes, y activa el balanceo de carga para redirigir las solicitudes a otra instancia cuando detecta un fallo.|

---

| Tácticas de Arquitectura asociadas al experimento | Descripción |
|-----|-----|
| **Redundancia** | Uso de múltiples instancias del Gestor de Incidentes para asegurar que, en caso de fallo, otras instancias puedan asumir las solicitudes sin interrupciones.|
| **Automático** | Activación automática del proceso de failover mediante el Balanceador de Carga sin intervención manual, garantizando que la redirección de las solicitudes ocurra en tiempo real.|
---

### Listado de componentes (Microservicios) Involucrados en el experimento

| Microservicio | Propósito y comportamiento esperado | Tecnología Asociada |
|----|----|----|
| **API Gateway** | Actuar como punto de entrada para todas las solicitudes de los usuarios y redirigirlas al Gestor de Incidentes. | AWS |
| **ColaSolicitudes** | Mantener las solicitudes en cola para ser procesadas por las instancias disponibles del Gestor de Incidentes. | AWS |
| **Monitor** | Detectar fallos en las instancias del Gestor de Incidentes y activar el balanceo de carga para redirigir las solicitudes. | AWS |
| **Balanceador de Carga** | Redirigir automáticamente las solicitudes a instancias del Gestor de Incidentes disponibles. | AWS |
| **Gestor de Incidentes (3 Instancias)** | Gestionar los incidentes reportados por los usuarios. En caso de fallo, las solicitudes deben ser redirigidas a otra instancia activa.| AWS |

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
