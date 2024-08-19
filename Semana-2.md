## **Documento del alcance**

### **EDT (Estructura de División del Trabajo) en formato árbol**
![EDT Arbol (1)](https://github.com/user-attachments/assets/f35cb4d4-c59a-4abb-914e-7556652573c0)

### **EDT (Estructura de División del Trabajo) en formato tabular**
| **ID** | **Nombre del Trabajo**                                | **Descripción**                                                        |
|--------|-------------------------------------------------------|------------------------------------------------------------------------|
| 1      | **Planificación del Proyecto**                        | Actividades relacionadas con la planificación del proyecto.             |
| 1.1    | Definición del alcance                                 | Definir claramente el alcance del proyecto.                             |
| 1.2    | Plan de gestión de tiempo                              | Crear un cronograma detallado para el proyecto.                         |
| 1.3    | Plan de gestión de recursos                            | Definir los recursos humanos y materiales necesarios.                   |
| 2      | **Desarrollo del Sistema Web**                        | Desarrollo del sistema principal que será utilizado en la web.          |
| 2.1    | Diseño de la interfaz de usuario                       | Crear el diseño de la interfaz de usuario para la aplicación web.       |
| 2.2    | Desarrollo del backend                                 | Desarrollar la lógica del servidor y base de datos.                     |
| 2.3    | Integración de APIs REST/GraphQL                       | Implementar y conectar APIs para la integración con sistemas externos.  |
| 2.4    | Implementación de tableros de control                  | Desarrollar tableros de control en tiempo real accesibles desde la web. |
| 2.5    | Pruebas y validación                                   | Probar y validar todas las funcionalidades desarrolladas.               |
| 3      | **Desarrollo del Sistema Móvil**                      | Desarrollo de la aplicación móvil para la gestión de incidencias.       |
| 3.1    | Diseño de la interfaz de usuario móvil                 | Crear el diseño de la interfaz de usuario para la app móvil.            |
| 3.2    | Desarrollo de la app móvil                             | Desarrollar la app móvil basada en el diseño aprobado.                  |
| 3.3    | Integración con el backend                             | Conectar la app móvil con el backend desarrollado.                      |
| 3.4    | Registro de incidencias multicanal                     | Implementar el registro de incidencias a través de diferentes canales.  |
| 3.5    | Pruebas y validación                                   | Probar y validar la app móvil y sus integraciones.                      |
| 4      | **Automatización y Gestión de Llamadas**              | Desarrollar y automatizar la gestión de llamadas dentro del sistema.    |
| 4.1    | Desarrollo del sistema de gestión de llamadas          | Desarrollar funcionalidades para la gestión de llamadas entrantes/salientes. |
| 4.2    | Implementación de llamadas automatizadas               | Automatizar llamadas para encuestas, telemercadeo y validación de incidentes. |
| 4.3    | Pruebas y validación                                   | Realizar pruebas para asegurar la correcta automatización de llamadas.  |
| 5      | **Implementación de IA y Analítica Predictiva**       | Desarrollar e integrar modelos de inteligencia artificial en el sistema.|
| 5.1    | Desarrollo de modelos de IA                            | Crear modelos de IA para soporte en la atención al cliente.             |
| 5.2    | Integración con el sistema                             | Integrar los modelos de IA en el sistema existente.                     |
| 5.3    | Pruebas y validación                                   | Validar la efectividad de los modelos de IA en situaciones reales.      |
| 6      | **Despliegue y Pruebas de Rendimiento**               | Desplegar el sistema y realizar pruebas de rendimiento.                 |
| 6.1    | Despliegue en la nube                                  | Implementar el sistema en un entorno de nube escalable.                 |
| 6.2    | Pruebas de carga y escalabilidad                       | Realizar pruebas para garantizar la capacidad de manejar picos de tráfico. |
| 6.3    | Ajustes finales y optimización                         | Realizar los ajustes necesarios para optimizar el rendimiento.          |
| 7      | **Entrega del Proyecto**                              | Finalización y entrega del proyecto al cliente.                         |
| 7.1    | Documentación del sistema                              | Preparar toda la documentación técnica y de usuario final.              |
| 7.2    | Capacitación al usuario final                          | Realizar sesiones de formación para los usuarios finales del sistema.   |
| 7.3    | Cierre del proyecto                                    | Concluir el proyecto con la entrega formal al cliente y revisión final. |
 
## Hoja de trabajo

### **Objetivos**

* **Objetivo 1:** 
> * **Descripción:** Implementar una plataforma de gestión de llamadas y comunicaciones para pequeñas y medianas empresas que permita manejar llamadas entrantes y salientes, integrándose eficientemente con los sistemas de información de los clientes. 
> * **Justificación:** Facilitar la automatización y la integración para mejorar la eficiencia y reducir costos en la atención al cliente. 

* **Objetivo 2:** 
> * **Descripción:** Desarrollar un sistema de facturación y reportes en tiempo real, accesible tanto desde una aplicación web como móvil, que permita a los clientes monitorear el comportamiento de sus servicios y costos asociados. 
> * **Justificación:** Proveer a los clientes de ABCall con información detallada y actualizada sobre su consumo y costos, mejorando la transparencia y la satisfacción del cliente. 

### **Restricciones de negocio**  

* **Restricción 1:**
> * **Descripción:** El proyecto debe completarse en un plazo de 16 semanas, con 8 semanas dedicadas al diseño arquitectónico y 8 semanas a la implementación de una prueba de concepto. 
> * **Impacto:** Esta restricción impone un cronograma rígido, limitando la capacidad para hacer modificaciones de alcance o ajustes significativos durante el desarrollo. 

* **Restricción 2:** 
> * **Descripción:** El equipo de trabajo se limita a un máximo de 4 personas para la arquitectura y 4 personas para el desarrollo durante las fases respectivas del proyecto. 
> * **Impacto:** La capacidad de trabajo está restringida, lo que requiere priorizar cuidadosamente las funcionalidades y asegurarse de una alta eficiencia en el uso de recursos. 

### **Restricciones de tecnología** 

* **Restricción 1:** 
> * **Descripción:** La integración con sistemas de información de los clientes debe realizarse mediante APIs REST y GraphQL, garantizando un manejo adecuado de errores y la adaptación de datos necesaria. 
> * **Impacto:** Limita las opciones tecnológicas a aquellas que soporten estas interfaces, lo cual puede restringir las opciones de tecnología para la integración. 

* **Restricción 2:**
> * **Descripción:** El sistema debe ser capaz de manejar 100 llamadas entrantes por minuto, con capacidad para escalar a 500 llamadas por minuto en situaciones de alta demanda. 
> * **Impacto:** Se debe garantizar una infraestructura capaz de soportar esta carga, afectando decisiones sobre escalabilidad y capacidad del sistema.

### **Requisitos de calidad**

* **Requisito de Calidad 1:** 
> * **Descripción:** Disponibilidad: El sistema debe ofrecer un servicio 7x24x365, garantizando la disponibilidad continua de todos los canales de comunicación para los usuarios. 
> * **Justificación:** La disponibilidad es crítica para asegurar que los servicios de atención al cliente estén siempre accesibles, especialmente en situaciones de emergencia. 

* **Requisito de Calidad 2:**
> * **Descripción:** Latencia: Las solicitudes de facturación y generación de reportes deben procesarse en menos de 2 segundos. 
> * **Justificación:** Un rendimiento rápido es esencial para mantener la satisfacción del cliente y garantizar la eficiencia operativa

### **Backlog de arquitectura**

* En [Jira](https://miso-pf2024-2-grupo8.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog?selectedIssue=SCRUM-17&atlOrigin=eyJpIjoiNzM5YzVhZjA0NzMzNGM2NTgxZThlNTc5M2NkNDFkNjUiLCJwIjoiaiJ9) dejamos detallado el backlog de la arquitectura.

![image](https://github.com/user-attachments/assets/e3a7c188-20ce-4476-961b-5f50b285946c)


## **Documento de estrategia de pruebas** 

## **Visión de arquitectura**
