## Vista Funcional
![image](https://github.com/user-attachments/assets/925dfc43-fa98-4666-9f8a-564c6b140a23)

### Justificación
- El **balanceador de carga** distribuye las solicitudes entrantes entre las instancias del **servicio de llamadas** y asegura que ninguna instancia sea sobrecargada.
- Este diseño permite que el servicio de llamadas se escale hasta N veces, garantizando que se puedan manejar picos de tráfico sin afectar el rendimiento.

## Vista de Despliegue
![image](https://github.com/user-attachments/assets/36c56cfa-88b0-4f33-b259-d28433d67d91)

### Justificación
- **El balanceador de carga** se despliega en un nodo separado para recoger todas las solicitudes, garantizando que pueda funcionar independientemente y manejar grandes volúmenes de tráfico.
- **El servicio de llamada**s también se despliega en un nodo independiente, lo que permite que este servicio se auto escale sin depender de otros componentes o sobrecargar el nodo del balanceador. 

## Vista de Información
![image](https://github.com/user-attachments/assets/aa41ed9b-a413-4603-b782-06eea8a545ab)

### Justificación
- El **API Gateway** actúa como un intermediario central, recibiendo las solicitudes tanto de dispositivos móviles como del portal web, y gestionando la comunicación con los microservicios a través del **balanceador de carga**. El balanceador distribuye las solicitudes entre los microservicios, como el gestor de llamadas, incidentes, correos y facturación. Además, un componente de **monitorización** está encargado de verificar continuamente el rendimiento del sistema, permitiendo ajustes automáticos y escalabilidad en caso de aumentos en la demanda. Esto asegura que el sistema maneje eficientemente las solicitudes, manteniendo el rendimiento y la disponibilidad.

## Pruebas de Arquitectura

Aquí tienes las **pruebas de arquitectura** correspondientes a la historia de arquitectura **HA002**, enfocada en la **escalabilidad** del sistema para manejar hasta 5000 consultas por minuto, manteniendo un tiempo de respuesta por debajo de 3 segundos durante eventos de alta demanda.

---

### **Prueba de Arquitectura**

| **Item**                            | **Descripción**                                                                                                                                                    |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Título del Experimento**          | Prueba de Escalabilidad del API Gateway                                                                                                                             |
| **Propósito del Experimento**       | Validar que el API Gateway pueda manejar 5000 consultas por minuto durante eventos de alta demanda sin comprometer el tiempo de respuesta.                           |
| **Resultados Esperados**            | El sistema debe mantener un tiempo de respuesta inferior a 3 segundos bajo una carga de hasta 5000 consultas por minuto, con escalabilidad automática según la demanda. |
| **Recursos Requeridos**             | - Entorno de pruebas en la nube<br>- Herramientas de monitoreo<br>- Simuladores de carga (JMeter)<br>- Personal técnico para configuración y ejecución de pruebas |
| **Elementos de Arquitectura Involucrados** | - API Gateway<br>- Load Balancer<br>- Clúster de Microservicios<br>- Auto Scaling Group<br>- Servicios de Monitoreo (Prometheus, Grafana)                            |
| **Esfuerzo Estimado**               | Aproximadamente 3 semanas, incluyendo la configuración del entorno, ejecución de pruebas de carga, análisis de resultados y ajustes necesarios en la infraestructura. |

---

| **Item**                        | **Descripción**                                                                                                                                                      |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Punto de sensibilidad**        | Capacidad del API Gateway de manejar grandes volúmenes de tráfico sin degradar el rendimiento ni aumentar la latencia.                                               |
| **Historia de arquitectura**     | El sistema debe soportar picos de hasta 5000 consultas por minuto, manteniendo un tiempo de respuesta inferior a 3 segundos.                                        |
| **Nivel de incertidumbre**       | - Comportamiento del API Gateway bajo picos extremos<br>- Impacto en la latencia y uso de recursos<br>- Capacidad del balanceador de carga en la distribución dinámica |

---

| **Patrones de Arquitectura Asociados al Experimento** | **Descripción**                                                                                                                                                |
|------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Microservicios**                                   | Permiten escalar individualmente cada servicio según la demanda, manteniendo el API Gateway como un punto central de entrada para la distribución de tráfico.    |
| **Balanceo de Carga**                                | Distribuye la carga entre los microservicios disponibles para evitar cuellos de botella en el API Gateway.                                                      |
| **Autoescalado**                                     | Ajusta automáticamente la cantidad de recursos en función de la carga, asegurando que el sistema mantenga la estabilidad.                                       |

---

| **Tácticas de Arquitectura Asociadas al Experimento** | **Descripción**                                                                                                                                                  |
|------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Escalabilidad Horizontal**                         | Incrementar el número de instancias de microservicios para manejar mayores volúmenes de tráfico sin afectar el rendimiento del sistema.                           |
| **Monitoreo y Observabilidad**                       | Implementación de herramientas de monitoreo que rastrean el rendimiento del sistema en tiempo real, identificando cuellos de botella y activando el autoescalado.  |
| **Autoescalado**                                     | Configuración de contenedores para escalar automáticamente el número de contenedores del API Gateway y los microservicios según la carga de trabajo actual.         |