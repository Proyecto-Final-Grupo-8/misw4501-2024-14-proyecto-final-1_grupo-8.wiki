El objetivo principal es diseñar una infraestructura robusta que pueda manejar hasta 500 llamadas por minuto sin degradar el servicio, mediante la implementación de autoescalado y pruebas de carga exhaustivas. A continuación, se presentan los diferentes diagramas que describen la arquitectura desde varias perspectivas, junto con la planificación de las pruebas de arquitectura necesarias para validar la solución.

## Vista Funcional
![image](https://github.com/user-attachments/assets/a00dc008-8b0e-4ffe-b3f0-71f3d75fcbb7)

### Justificación
- El **API Gateway** centraliza las solicitudes que son distribuidas por el **balanceador de carga** entre los microservicios. Estos microservicios, monitoreados constantemente, se **autoescalan** según la demanda para garantizar un **rendimiento óptimo** y la **disponibilidad** del servicio en todo momento.

## Vista de Despliegue
![image](https://github.com/user-attachments/assets/af8ee21c-4a3a-471d-bbb4-56692dba6b40)

### Justificación
- El **balanceador de carga** distribuye las solicitudes entre los microservicios desplegados en contenedores. Cada microservicio está alojado en su propio contenedor para garantizar **aislamiento** y **escalabilidad**. El **API Gateway** actúa como el punto de entrada para las solicitudes desde dispositivos móviles y web, mientras que el componente de **monitorización** asegura el **autoescalado** automático para mantener un rendimiento óptimo del sistema bajo alta demanda.

## Vista de Información
![image](https://github.com/user-attachments/assets/aa41ed9b-a413-4603-b782-06eea8a545ab)

### Justificación
- El **API Gateway** actúa como un intermediario central, recibiendo las solicitudes tanto de dispositivos móviles como del portal web, y gestionando la comunicación con los microservicios a través del **balanceador de carga**. El balanceador distribuye las solicitudes entre los microservicios, como el gestor de llamadas, incidentes, correos y facturación. Además, un componente de **monitorización** está encargado de verificar continuamente el rendimiento del sistema, permitiendo ajustes automáticos y escalabilidad en caso de aumentos en la demanda. Esto asegura que el sistema maneje eficientemente las solicitudes, manteniendo el rendimiento y la disponibilidad.

## Pruebas de Arquitectura

| Item                             | Descripción                                                                                                                                                  |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Título del Experimento**       | Prueba de Escalabilidad y Resiliencia del Sistema de Gestión de Llamadas                                                                                      |
| **Propósito del Experimento**    | Validar la capacidad del sistema para manejar picos de tráfico de hasta 500 llamadas por minuto sin degradación en el rendimiento del servicio.               |
| **Resultados Esperados**         | El sistema debe mantener un tiempo de respuesta inferior a 200ms bajo una carga de hasta 500 llamadas por minuto, con escalabilidad automática según la demanda. |
| **Recursos Requeridos**          | - Entorno de pruebas en la nube<br>- Herramientas de monitoreo<br>- Simuladores de carga (JMeter)|
| **Elementos de Arquitectura Involucrados** | - Load Balancer<br>- Servidores de Aplicación<br>- Clúster de Microservicios<br>- Clúster de Bases de Datos<br>- Auto Scaling Group<br>- Servicios de Monitoreo |
| **Esfuerzo Estimado**            | Aproximadamente 2 semanas, incluyendo la configuración del entorno, ejecución de pruebas de carga, análisis de resultados, y ajustes necesarios en la infraestructura.|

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
| **Autoescalado**                   | Uso de autoescalado de contenedores, añadiendo o removiendo instancias de servicios según la carga en tiempo real.                |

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
| **Gestión de Llamadas**     | Procesar, enrutar y gestionar las llamadas entrantes y salientes, garantizando que se mantenga el tiempo de respuesta bajo carga extrema.         | **Lenguaje:** Python<br>**Framework:** Flask  |
| **Notificaciones**          | Manejar el envío de notificaciones relacionadas con las llamadas y otros eventos del sistema, asegurando la entrega oportuna durante picos de carga. | **Lenguaje:** Python<br>**Framework:** Flask<br>**Servicios:** AWS |
| **Auto Scaling Group**      | Aumentar o disminuir el número de instancias de microservicios en función de la demanda, garantizando que los recursos sean adecuados en todo momento. | **Tecnología:** Kubernetes|