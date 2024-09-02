## Vista Funcional
![image](https://github.com/user-attachments/assets/8c5505fc-cdb3-43a5-9bef-a44d5dbc8dc0)

### Justificación:
* Monitor: La inclusión de un componente de monitoreo dedicado es fundamental para la arquitectura orientada a la resiliencia de ABCall. Este patrón permite la supervisión continua del estado de los microservicios críticos, en este caso, el servicio GestorIncidentes. Al detectar anomalías, el Monitor puede activar mecanismos de recuperación de manera inmediata, lo que garantiza que cualquier fallo sea identificado y gestionado antes de que cause un impacto significativo en la disponibilidad del sistema.

## Vista Despliegue
![image](https://github.com/user-attachments/assets/e471bda6-4ecc-4efe-b5db-15954971d95f)

### Justificación:
* El diagrama de despliegue muestra que el Monitor está integrado dentro del API Gateway, supervisando continuamente la salud de los microservicios GestorIncidentes y AWS. Este diseño es adecuado para garantizar que cualquier anomalía o fallo en los servicios sea detectado de manera inmediata, permitiendo que el sistema reaccione rápidamente para mantener la disponibilidad y el rendimiento.

* El despliegue de cada microservicio en su propio contenedor, como se muestra en el diagrama, asegura un alto grado de aislamiento y escalabilidad. Esto es crucial en un entorno de microservicios donde la capacidad de cada componente para escalar de manera independiente es fundamental. En el caso de ABCall, que maneja operaciones críticas como la gestión de incidentes, esta arquitectura permite que cada microservicio maneje su carga específica sin afectar a los demás, lo que contribuye a la robustez y resiliencia general del sistema.

## Vista de Información
![image](https://github.com/user-attachments/assets/dbee95ca-8484-4b57-8ee8-da5c1ecb5dfa)

### Justificación:
La conexión del GestorIncidentes al Monitor asegura que cualquier anomalía o fallo en la gestión de incidentes sea detectado y abordado inmediatamente, lo cual es esencial para mantener la continuidad del servicio. Al mismo tiempo, la arquitectura permite que el API Gateway gestione de manera eficiente el flujo de solicitudes hacia diferentes microservicios, lo que mejora la escalabilidad y la resiliencia del sistema. Esto es especialmente importante para ABCall, ya que soporta múltiples canales de comunicación y requiere un sistema capaz de manejar altas demandas sin comprometer el rendimiento ni la disponibilidad.

## Pruebas de Arquitectura

|Item|Descripción|
|---------|-----------|
|Titulo del Experimento|Validación del Mecanismo de Recuperación Rápida con Detección de Fallas utilizando Monitor en el Servicio de GestorIncidentes|
|Propósito del experimento|Evaluar la efectividad del patrón de Detección de Fallas con Monitor para asegurar la recuperación rápida del servicio GestorIncidentes en menos de 5 minutos tras un fallo crítico.|
|Resultados Esperados|Se espera que el sistema detecte automáticamente una falla en el servicio GestorIncidentes, active los mecanismos de failover y restauración, y vuelva a un estado operativo completo en menos de 5 minutos.|
|Recursos Requeridos|AWS, Servicios de Monitorización, personal técnico para configurar y ejecutar pruebas, herramientas de simulación de fallos.|
|Elementos de Arquitectura Involucrados|Monitor, GestorIncidentes, AWS, API Gateway|
|Esfuerzo Estimado|2 semanas para configurar el experimento, ejecutar las pruebas, analizar resultados, y documentar conclusiones.|

|Item|Descripción|
|-----|-----|
|Punto de sensibilidad|La capacidad del Monitor para detectar fallas en tiempo real y activar los procesos de recuperación dentro del tiempo límite.|
|Historia de arquitectura|HU007: Como arquitecto de software, quiero implementar un mecanismo de recuperación rápida para que el sistema pueda restaurar su funcionamiento en menos de 5 minutos después de un fallo crítico.|
|Nivel de incertidumbre|Medio - Dependencia en la precisión del Monitor para detectar y responder a fallas, y en la capacidad de AWS para manejar el failover sin pérdida de datos.|


|Patrones de Arquitectura Asociados al Experimento|Descripción|
|-----|-----|
|Detección de Fallas Monitor|Supervisión continua del estado del sistema.|



|Tácticas de Arquitectura asociadas al experimento|Descripción|
|-----|-----|
|Redundancia|Uso de réplicas y backups para asegurar que los datos estén disponibles en múltiples ubicaciones.|
|Automático|Cambio automático a una réplica en caso de fallo de la instancia principal.|

### Listado de compones (Microservicios) Involucrados en el experimento
|Microservicio| Propósito y comportamiento esperado|Tecnología Asociada|
|----|----|----|
|GestorIncidentes|Gestión de incidentes reportados, incluyendo registro, seguimiento, y escalamiento. Debe ser capaz de recuperar su operación después de un fallo en menos de 5 minutos.|AWS|
|Monitor|Supervisar continuamente el estado del GestorIncidentes, detectar fallas y activar mecanismos de failover y restauración.|AWS|
|Backup & Replicas|Almacenar y gestionar copias de seguridad de los datos de incidentes, permitiendo la restauración rápida en caso de fallo.|AWS|

