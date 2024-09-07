## Vista Funcional
![image](https://github.com/user-attachments/assets/566582ad-7094-4ef9-a173-ba1cb967751b)


### Justificación:
El diagrama funcional muestra una arquitectura basada en microservicios diseñada para asegurar la disponibilidad 24x7 de ABCall, con un enfoque en la resiliencia y escalabilidad del sistema.
* API Gateway como punto central:
El API Gateway es el punto de entrada para todas las solicitudes de los usuarios, gestionando las interacciones tanto para la appMóvil como para el portalWeb. Esto asegura que el sistema esté centralizado y pueda manejar las solicitudes de forma eficiente, distribuyéndolas a los microservicios correspondientes.
Esta arquitectura garantiza que el API Gateway pueda desacoplar las solicitudes de los clientes y gestionar los flujos hacia los diferentes microservicios sin sobrecargar a ningún componente en particular.

* Monitoreo continuo y chequeos de salud:
El Monitor está conectado a los microservicios críticos como el Gestor de Incidentes y Gestor de Llamadas, realizando chequeos de salud continuos. Esta capacidad de monitoreo garantiza que cualquier fallo sea detectado de inmediato, y que el sistema pueda responder rápidamente mediante acciones correctivas, manteniendo la disponibilidad en todo momento.
Este patrón de monitoreo es clave para asegurar la disponibilidad del 99.99%, ya que el sistema está preparado para detectar problemas y activar procesos de recuperación automática en caso de fallos.

* Microservicios esenciales desacoplados:
Servicios como Gestor de Llamadas y Gestor de Incidentes, están desacoplados y pueden escalar de forma independiente según la demanda. Esto es crucial en un sistema que maneja múltiples solicitudes de usuarios simultáneos a través de diferentes canales (llamadas, incidentes, consultas).

* Estructura para escalar y recuperar datos:
La conexión entre los microservicios y AWS proporciona una solución sólida para el almacenamiento y la recuperación de datos, con backups automáticos y escalabilidad en la nube. Esto es esencial para mantener la integridad de los datos y la disponibilidad del sistema, incluso bajo cargas pesadas o fallos en componentes individuales.

## Vista Despliegue
![image](https://github.com/user-attachments/assets/df9d2c8f-6f58-48a9-bcbe-7c7e19bb792d)

### Justificación:
El diagrama de despliegue refleja la estructura de los microservicios de ABCall distribuidos en contenedores dentro de la nube, lo cual es esencial para garantizar la disponibilidad 24x7 y la escalabilidad de los servicios. Cada componente clave está diseñado para funcionar de manera autónoma dentro de su propio contenedor, lo que maximiza la resiliencia del sistema ante fallos y permite una recuperación rápida.
* Despliegue en Contenedores:
Los microservicios críticos, como GestorIncidentes y GestorLlamadas, están desplegados en contenedores individuales. Esto asegura un alto grado de aislamiento, lo que permite que cada microservicio escale de manera independiente según la demanda. Esta estrategia es crucial en un sistema que requiere una disponibilidad continua y una rápida respuesta a los fallos, garantizando que las interrupciones en un servicio no afecten a los demás.

* Monitorización Continua con el Monitor:
El servicio de Monitor está desplegado en su propio contenedor y realiza chequeos de salud a los microservicios esenciales. Esta arquitectura permite detectar fallos rápidamente y activar los mecanismos de recuperación automática (como reinicios de contenedores o failover), asegurando que se mantenga la disponibilidad del 99.99%.
El Monitor también está conectado a otros servicios, como GestorIncidentes y GestorLlamadas, los cuales son fundamentales para las operaciones del sistema.

* Gestión de Almacenamiento y Notificaciones con AWS:
El despliegue del servicio AWS asegura que los datos del sistema, incluidas las copias de seguridad y las notificaciones, sean gestionados eficientemente. Los contenedores que manejan las operaciones de almacenamiento de datos (como GestorFacturación y GestorContratos) dependen de este servicio para asegurar la persistencia y la integridad de los datos.

## Vista de Información
![image](https://github.com/user-attachments/assets/704045de-86c8-444a-9ccc-50cba3f804e6)

### Justificación:
El diagrama de información muestra cómo los datos fluyen entre los microservicios dentro del sistema de ABCall. La arquitectura está diseñada para asegurar que los microservicios críticos puedan procesar y compartir la información de manera eficiente, garantizando la alta disponibilidad y el rendimiento continuo.
* Interacciones a través del API Gateway:
El API Gateway sirve como el punto de entrada central para todas las solicitudes provenientes de appMóvil y portalWeb. Esto permite que las interacciones de los usuarios con el sistema sean gestionadas de manera centralizada y eficiente.

* Monitoreo y Salud del Sistema:
El Monitor está configurado para realizar chequeos de salud (Health Check) sobre microservicios esenciales como GestorIncidentes y GestorLlamadas. Este monitoreo constante asegura que los microservicios críticos estén funcionando correctamente y garantiza que se mantenga la disponibilidad del 99.99%.
El flujo de información entre el Monitor y los microservicios permite que se tomen decisiones automáticas para restablecer el funcionamiento en caso de fallos, lo que es clave para la alta disponibilidad requerida por el sistema.

* Integración con AWS:
El servicio AWS está integrado para proporcionar almacenamiento y procesamiento de datos robustos. Esto es crucial para la recuperación y protección de los datos, asegurando que el sistema sea resiliente y pueda restaurar la información rápidamente en caso de fallos.

## Pruebas de Arquitectura

|Item|Descripción|
|---------|-----------|
|Titulo del Experimento|Validación de la Disponibilidad 24x7 en el Sistema ABCall utilizando Monitor de Detección de Fallas y Escalabilidad Automática|
|Resultados Esperados|Se espera que el sistema mantenga una disponibilidad del 99.99% durante el año, con detección automática de fallos y recuperación rápida sin intervención manual.|
|Recursos Requeridos|AWS para infraestructura en la nube, Monitor para detección de fallos, herramientas de simulación de carga, personal técnico para pruebas.|
|Elementos de Arquitectura Involucrados|Monitor, API Gateway, GestorIncidentes, AWS (servicios de almacenamiento y backups), GestorFacturación, otros microservicios críticos (GestorLlamadas).|
|Esfuerzo Estimado|Aproximadamente 2 semanas|

|Item|Descripción|
|-----|-----|
|Punto de sensibilidad|La capacidad del Monitor para detectar fallas en tiempo real y activar mecanismos de recuperación automática en menos de 5 minutos.|
|Historia de arquitectura|Como Arquitecto del servicio API Gateway, cuando el API no registra la confirmación del Gestor de Incidentes, dado que ocurre un fallo en el microservicio, quiero que el sistema redirija automáticamente las solicitudes a otra instancia para mantener la disponibilidad del servicio. Esto debe suceder con un tiempo de recuperación menor o igual a 1 minuto.|
|Nivel de incertidumbre|Bajo a Medio: Dependencia en la correcta configuración del Monitor y los mecanismos de failover. Confianza en los servicios de AWS para la recuperación de datos.|


|Patrones de Arquitectura Asociados al Experimento|Descripción|
|-----|-----|
|Detección de Fallas Monitor|Patrón de arquitectura que permite detectar fallas en tiempo real y activar la recuperación sin intervención manual.|



|Tácticas de Arquitectura asociadas al experimento|Descripción|
|-----|-----|
|Redundancia|Réplicas de microservicios críticos como GestorIncidentes y backups automáticos.|
|Automático|Recuperación automática activada por el Monitor sin intervención humana.|

### Listado de compones (Microservicios) Involucrados en el experimento
|Microservicio| Propósito y comportamiento esperado|Tecnología Asociada|
|----|----|----|
|GestorIncidentes|Gestionar la creación, seguimiento y resolución de incidentes reportados por los usuarios. Debe estar disponible 24x7 y responder en menos de 5 minutos en caso de fallo.|AWS|
|Monitor|Supervisar los microservicios críticos, realizar chequeos de salud y activar mecanismos de recuperación automática.|AWS|
|Backup & Replicas|Asegurar la redundancia de datos y la capacidad de restaurar el sistema en caso de fallo utilizando copias de seguridad y réplicas.|AWS|

