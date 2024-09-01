## Patron de Cola de Mensajes - Comunicación Asíncrona
Con el objetivo de beneficiar la comunicación entre los diferentes servicios y complementar la estrategia del uso de un API Getway, se diseña la arquitectura presentada en los diagramas siguiendo principios sólidos de diseño, como el desacoplamiento y la escalabilidad. La implementación de la comunicación asincrónica mediante colas es un patrón reconocido para mejorar la resiliencia y la capacidad de respuesta en sistemas distribuidos.

Este enfoque asegura que ABCall puede manejar picos de carga, realizar operaciones críticas en segundo plano, y mejorar la experiencia del usuario al reducir la latencia percibida.

## Vista Funcional
![E1](https://github.com/user-attachments/assets/f1d7835f-8a94-470f-9d5a-5a02b503d804)

### Justificación:
* ColaSolicitudes: La introducción de un servicio de cola de solicitudes nos ayuda para manejar la comunicación asincrónica. Este patrón permite desacoplar los microservicios, facilitando que las solicitudes sean gestionadas de manera eficiente y en orden, sin necesidad de que el emisor y receptor estén activos al mismo tiempo.

* Este patrón es especialmente útil en situaciones de alta demanda o cuando los microservicios tienen que procesar operaciones intensivas que no pueden ser resueltas inmediatamente. Para ABCall, esto asegura que las solicitudes de los usuarios, como la creación de incidentes o la verificación de facturación, sean manejadas de manera eficiente y sin sobrecargar el sistema.

## Vista Despliegue
![E2](https://github.com/user-attachments/assets/4d4c8b77-302f-4bd9-b695-436261395655)

### Justificación:
* El diagrama de despliegue muestra que ColaSolicitudes está desplegada en un contenedor separado en la nube. Esta separación es adecuada para asegurar que la cola pueda escalar independientemente y manejar un gran volumen de solicitudes sin impactar negativamente en los otros servicios.
 
* Además, el despliegue de cada microservicio en su propio contenedor asegura un alto grado de aislamiento y escalabilidad, lo cual es esencial para manejar la carga variable en un sistema como ABCall que maneja múltiples canales de comunicación.


## Vista de Información
![E3](https://github.com/user-attachments/assets/f4451f67-9b75-4ce2-a8b6-7ca5a05a5861)

### Justificación:
* Los servicios como gestorMensajes y gestorAnalistas están conectados a la cola, lo que les permite procesar las solicitudes de manera asíncrona. Esto es importante para ABCall, ya que permite manejar las notificaciones y análisis sin bloquear las operaciones principales, mejorando así la eficiencia y la capacidad de respuesta del sistema.

## Pruebas de Arquitectura

|Item|Descripción|
|---------|-----------|
|Titulo del Experimento||
|Propósito del experimento||
|Resultados Esperados||
|Recursos Requeridos||
|Elementos de Arquitectura Involucrados||
|Esfuerzo Estimado||

|Item|Descripción|
|-----|-----|
|Punto de sensibilidad||
|Historia de arquitectura||
|Nivel de incertidumbre||


|Patrones de Arquitectura Asociados al Experimento|Descripción|
|-----|-----|
|||
|||



|Tácticas de Arquitectura asociadas al experimento|Descripción|
|-----|-----|
|||
|||
|||

### Listado de compones (Microservicios) Involucrados en el experimento
|Microservicio| Propósito y comportamiento esperado|Tecnología Asociada|
|----|----|----|
||||
||||
||||

