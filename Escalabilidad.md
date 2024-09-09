> **Nota:** Los diagrmas presentados no muestran el total de los componentes, se enfocan en los elementos que se verian afectados o involucrados.

## Vista Funcional
![Untitled](https://github.com/user-attachments/assets/4fea4816-5f65-431a-b95b-1c4e13051e87)

### Justificación
- El **balanceador de carga** distribuye las solicitudes entrantes entre las instancias del **servicio de llamadas** y asegura que ninguna instancia sea sobrecargada.
- Este diseño permite que el servicio de llamadas se escale hasta N veces, garantizando que se puedan manejar picos de tráfico sin afectar el rendimiento.

## Vista de Despliegue
![Untitled](https://github.com/user-attachments/assets/12919e54-b81d-4f24-9801-ff4b06e65c6a)

### Justificación
- **El balanceador de carga** se despliega en un nodo separado para recoger todas las solicitudes, garantizando que pueda funcionar independientemente y manejar grandes volúmenes de tráfico.
- **El servicio de llamada**s también se despliega en un nodo independiente, lo que permite que este servicio se auto escale sin depender de otros componentes o sobrecargar el nodo del balanceador. 

## Vista de Información
![Untitled](https://github.com/user-attachments/assets/984c42af-dd87-467c-8bae-287465797df8)

### Justificación
- El diagrama se enfoca en cómo el sistema ABCall maneja la escalabilidad automática. El balanceador de carga distribuye las solicitudes entre las instancias del gestor de llamadas, mientras que el monitor detecta picos de tráfico y activa el autoescalado, creando nuevas instancias según sea necesario.

- Este mecanismo de autoescalado garantiza que el sistema pueda crecer de forma horizontal, adaptándose a aumentos en la demanda y asegurando que el rendimiento no se degrade, manteniendo tiempos de respuesta óptimos.

## Pruebas de Arquitectura

Aquí tienes las **pruebas de arquitectura** correspondientes a la historia de arquitectura **HA002**, enfocada en la **escalabilidad** del sistema para manejar hasta 5000 consultas por minuto, manteniendo un tiempo de respuesta por debajo de 3 segundos durante eventos de alta demanda.

---

### **Prueba de Arquitectura**

| **Item**                            | **Descripción**                                                                                                                                                    |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Título del Experimento**          | Prueba de Escalabilidad del servicio de llamadas                                                                                                                             |
| **Propósito del Experimento**       | Validar que el servicio de llamadas pueda manejar 5000 consultas por minuto durante eventos de alta demanda sin comprometer el tiempo de respuesta.                           |
| **Resultados Esperados**            | El sistema debe mantener un tiempo de respuesta inferior a 3 segundos bajo una carga de hasta 5000 consultas por minuto, con escalabilidad automática según la demanda. |
| **Recursos Requeridos**             | - Entorno de pruebas en la nube<br>- Herramientas de monitoreo<br>- Simuladores de carga (JMeter)<br>- Personal técnico para configuración y ejecución de pruebas |
| **Elementos de Arquitectura Involucrados** |- Load Balancer<br>- Microservicio de Llamadas<br>- Auto Scaling Group<br>- Servicios de Monitoreo (Prometheus, Grafana)                            |
| **Esfuerzo Estimado**               | Aproximadamente 2 semanas, incluyendo la configuración del entorno, ejecución de pruebas de carga, análisis de resultados y ajustes necesarios en la infraestructura. |

---

| **Item**                        | **Descripción**                                                                                                                                                      |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Punto de sensibilidad**        | Capacidad del servicio de llamadas de manejar grandes volúmenes de tráfico sin degradar el rendimiento ni aumentar la latencia.                                               |
| **Historia de arquitectura**     | Como una empresa cliente, cuando se presenta un aumento masivo de consultas y transacciones en eventos especiales, dado que la operación es normal pero de alta demanda, quiero que el sistema maneje hasta 5000 consultas por minuto al servicio de llamadas sin afectar el rendimiento para mantener la continuidad del servicio. Esto debe suceder con un tiempo de respuesta por debajo de 3 segundos.                                        |
| **Nivel de incertidumbre**       | **Moderado**<br>- Comportamiento del API Gateway bajo picos extremos<br>- Impacto en la latencia y uso de recursos<br>- Capacidad del balanceador de carga en la distribución dinámica |

---

| **Patrones de Arquitectura Asociados al Experimento** | **Descripción**                                                                                                                                                |
|------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Microservicios**                                   | Permiten escalar individualmente el servicio de llamadas según la demanda.    |
| **Balanceo de Carga**                                | Distribuye la carga entre el servicio de llamadas para evitar cuellos de botella en el API Gateway.                                                      |
| **Autoescalado**                                     | Ajusta automáticamente la cantidad de recursos en función de la carga, asegurando que el sistema mantenga la estabilidad.                                       |

---

| **Tácticas de Arquitectura Asociadas al Experimento** | **Descripción**                                                                                                                                                  |
|------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Escalabilidad Horizontal**                         | Incrementar el número de instancias de microservicios para manejar mayores volúmenes de tráfico sin afectar el rendimiento del sistema.                           |
| **Monitoreo y Observabilidad**                       | Implementación de herramientas de monitoreo que rastrean el rendimiento del sistema en tiempo real, identificando cuellos de botella y activando el autoescalado.  |
| **Autoescalado**                                     | Configuración de contenedores para escalar automáticamente el número de contenedores del API Gateway y los microservicios según la carga de trabajo actual.         |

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
| Diego Correa | Implementación de Load Balancer y contenedores docker en AWS para el auto escalado | 9 |
| David Salamanca | Pruebas para validar que el balanceador de carga genera nuevas instancias para el servicio de llamadas | 5 |
| Daniela Baez | Análisis de resultados y ajustes en la arquitectura según el comportamiento bajo carga | 5 |
| Daniela Baez | Documentación del experimento y conclusiones | 4 |
