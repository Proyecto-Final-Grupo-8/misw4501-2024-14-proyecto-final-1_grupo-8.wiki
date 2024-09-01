El objetivo principal es diseñar una infraestructura robusta que pueda manejar hasta 500 llamadas por minuto sin degradar el servicio, mediante la implementación de autoescalado y pruebas de carga exhaustivas. A continuación, se presentan los diferentes diagramas que describen la arquitectura desde varias perspectivas, junto con la planificación de las pruebas de arquitectura necesarias para validar la solución.

## Vista Funcional
![Escalabilidad Vista Funcional](https://github.com/user-attachments/assets/8773c8c3-d112-432a-a907-cce8ee5468b7)

### Justificación
- Este diagrama muestra cómo los diferentes componentes del sistema interactúan para manejar altos volúmenes de tráfico, asegurando que el sistema pueda escalar horizontal y verticalmente sin comprometer el rendimiento ni la disponibilidad. Es particularmente útil en contextos donde se esperan picos de carga y se requiere que el sistema distribuya las solicitudes de manera eficiente.

## Vista de Despliegue
![Escalabilidad Despliegue](https://github.com/user-attachments/assets/dd78e7ee-b2ab-475a-a113-e6159aabe049)

### Justificación
- Este diagrama de despliegue ilustra cómo los componentes del sistema están distribuidos a través de la infraestructura. Se enfoca en la distribución física y lógica de los servidores y servicios para asegurar que el sistema sea escalable, resistente a fallos, y eficiente en el manejo de la carga.

## Vista de Información
![Escalabilidad Informacion](https://github.com/user-attachments/assets/2bc1377a-a55d-4b04-8c7e-3d0319230885)

### Justificación
- Este diagrama muestra cómo se gestionan los datos dentro del sistema, asegurando la integridad, disponibilidad y rendimiento de la información. Es crucial en sistemas escalables donde el manejo eficiente de grandes volúmenes de datos es una prioridad.

## Pruebas de Arquitectura

| Item                             | Descripción                                                                                                                                                  |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Título del Experimento**       | Prueba de Escalabilidad y Resiliencia del Sistema de Gestión de Llamadas                                                                                      |
| **Propósito del Experimento**    | Validar la capacidad del sistema para manejar picos de tráfico de hasta 500 llamadas por minuto sin degradación en el rendimiento del servicio.               |
| **Resultados Esperados**         | El sistema debe mantener un tiempo de respuesta inferior a 200ms bajo una carga de hasta 500 llamadas por minuto, con escalabilidad automática según la demanda. |
| **Recursos Requeridos**          | - Entorno de pruebas en la nube con Kubernetes<br>- Herramientas de monitoreo (Prometheus, Grafana)<br>- Simuladores de carga (JMeter, Locust)<br>- Personal técnico para configuración y ejecución de pruebas|
| **Elementos de Arquitectura Involucrados** | - Load Balancer<br>- Servidores de Aplicación<br>- Clúster de Microservicios<br>- Clúster de Bases de Datos<br>- Auto Scaling Group<br>- Servicios de Monitoreo |
| **Esfuerzo Estimado**            | Aproximadamente 4 semanas, incluyendo la configuración del entorno, ejecución de pruebas de carga, análisis de resultados, y ajustes necesarios en la infraestructura.|

---

| Item                        | Descripción                                                                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Punto de sensibilidad**   | Capacidad del sistema de autoescalarse eficientemente bajo cargas máximas y de ajustarse dinámicamente a la demanda sin degradación de servicio.               |
| **Historia de arquitectura**| El sistema ha sido diseñado para soportar cargas de hasta 300 llamadas por minuto, pero este experimento busca validar la escalabilidad a 500 llamadas por minuto. |
| **Nivel de incertidumbre**  | - Comportamiento del autoescalado bajo cargas extremas<br>- Impacto en la latencia de las llamadas durante el escalado<br>- Capacidad de monitoreo para reaccionar adecuadamente a picos de tráfico. |

---

| Patrones de Arquitectura Asociados al Experimento | Descripción                                                                                                                                                  |
|---------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Microservicios**                                | Arquitectura compuesta por servicios pequeños e independientes que se comunican a través de APIs, permitiendo escalar de forma granular según la demanda.      |
| **Circuit Breaker**                               | Patrón que previene que una falla en un microservicio se propague a otros, manteniendo la estabilidad del sistema bajo carga elevada.                          |
| **Autoescalado con Kubernetes**                   | Uso de Kubernetes para gestionar el autoescalado de contenedores, añadiendo o removiendo instancias de servicios según la carga en tiempo real.                |

---

| Tácticas de Arquitectura Asociadas al Experimento | Descripción                                                                                                                                                  |
|---------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Escalabilidad Horizontal**                      | Incrementar el número de instancias de microservicios y servidores para manejar mayores volúmenes de tráfico sin afectar el rendimiento del sistema.          |
| **Tolerancia a Fallos**                           | Implementar estrategias como la replicación de datos y el uso de balanceadores de carga para asegurar que el sistema continúe operando incluso en caso de fallos.|
| **Monitoreo y Observabilidad**                    | Implementación de herramientas de monitoreo que rastrean el rendimiento del sistema en tiempo real, identificando cuellos de botella y activando el autoescalado.|
| **Autoescalado**                                  | Configuración de grupos de autoescalado en Kubernetes para ajustar automáticamente el número de contenedores en función de la carga de trabajo actual.          |

---

| Microservicio               | Propósito y Comportamiento Esperado                                                                                                              | Tecnología Asociada                    |
|-----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------|
| **Gestión de Llamadas**     | Procesar, enrutar y gestionar las llamadas entrantes y salientes, garantizando que se mantenga el tiempo de respuesta bajo carga extrema.         |  |
| **Gestión de Usuarios**     | Administrar la información de los usuarios, incluyendo autenticación, autorización y gestión de perfiles.                                        | **Lenguaje:** Python<br>**Framework:** Flask       |
| **Notificaciones**          | Manejar el envío de notificaciones relacionadas con las llamadas y otros eventos del sistema, asegurando la entrega oportuna durante picos de carga. | **Lenguaje:** Python<br>**Framework:** Flask<br>**Servicios:** AWS |
| **Cache Service**           | Almacenar en caché datos frecuentemente solicitados (como información de usuario y configuraciones) para reducir la latencia en el manejo de llamadas. | **Tecnología:** Redis                     |
| **Message Queue**           | Gestionar la comunicación asíncrona entre microservicios, asegurando que las tareas se procesen en paralelo sin afectar el rendimiento general.   | **Tecnología:** RabbitMQ |
| **Auto Scaling Group**      | Aumentar o disminuir el número de instancias de microservicios en función de la demanda, garantizando que los recursos sean adecuados en todo momento. | **Tecnología:** Kubernetes|