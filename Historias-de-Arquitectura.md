HA001 - Como <Fuente>, cuando <estimulo>, dado que <ambiente> quiero <descripción funcional> para <respuesta>. Esto debe suceder <Medida Respuesta>
---

| **ID**   | HA001                              |
|----------|-------------------------------------|
| **Nombre** | Disponibilidad 24x7                |
| **Descripción** | Como arquitecto del sistema, cuando los usuarios acceden al sistema a cualquier hora, dado que quiero garantizar que los servicios críticos estén siempre operativos, para asegurar la disponibilidad del 99.99%. Esto debe suceder distribuyendo los microservicios esenciales en múltiples servidores con balanceo de carga. |
| **Autor** | Diego Alejandro Correa             |

### Revisión
|Criterio|Comentario |Realizado por|
| --------------- | -------- |-------- |
|`Completa`| |||
|`Consistente`||||
|`Negociable`||||
|`Valiosa`||||
|`Estimable`||||
|`Pequeña`||||
|`Comprobable`||||

---

| **ID**   | HA002                              |
|----------|-------------------------------------|
| **Nombre** | Tiempo de Inactividad Permitido    |
| **Descripción** | Como arquitecto del sistema, cuando ocurre un fallo crítico en un servidor, dado que quiero minimizar el tiempo de inactividad, para restaurar los servicios rápidamente. Esto debe suceder implementando una estrategia de recuperación automática para que los servicios vuelvan en menos de 5 minutos. |
| **Autor** | Diego Alejandro Correa             |

### Revisión
|Criterio|Comentario |Realizado por|
| --------------- | -------- |-------- |
|`Completa`| |||
|`Consistente`||||
|`Negociable`||||
|`Valiosa`||||
|`Estimable`||||
|`Pequeña`||||
|`Comprobable`||||

---

| **ID**   | HA003                              |
|----------|-------------------------------------|
| **Nombre** | Resiliencia ante Fallos            |
| **Descripción** | Como arquitecto del sistema, cuando una instancia del gestor de llamadas deja de responder, dado que quiero que el sistema siga funcionando sin interrupciones, para mantener la disponibilidad del servicio. Esto debe suceder con la implementación de failover automático. |
| **Autor** | Diego Alejandro Correa             |

### Revisión
|Criterio|Comentario |Realizado por|
| --------------- | -------- |-------- |
|`Completa`| |||
|`Consistente`||||
|`Negociable`||||
|`Valiosa`||||
|`Estimable`||||
|`Pequeña`||||
|`Comprobable`||||

---

| **ID**   | HA004                              |
|----------|-------------------------------------|
| **Nombre** | Autoescalado                       |
| **Descripción** | Como arquitecto del sistema, cuando hay un aumento significativo en el tráfico, dado que quiero que el sistema maneje la demanda, para procesar las solicitudes sin demoras. Esto debe suceder configurando un sistema de autoescalado que añada instancias automáticamente. |
| **Autor** | Diego Alejandro Correa             |

### Revisión
|Criterio|Comentario |Realizado por|
| --------------- | -------- |-------- |
|`Completa`| |||
|`Consistente`||||
|`Negociable`||||
|`Valiosa`||||
|`Estimable`||||
|`Pequeña`||||
|`Comprobable`||||

---

| **ID**   | HA005                              |
|----------|-------------------------------------|
| **Nombre** | Escalabilidad Horizontal y Vertical|
| **Descripción** | Como arquitecto del sistema, cuando se necesiten añadir instancias de microservicios, dado que quiero que los componentes escalen de manera independiente, para manejar la carga futura sin afectar el rendimiento. Esto debe suceder permitiendo que los microservicios escalen horizontalmente sin interrumpir los demás servicios. |
| **Autor** | Diego Alejandro Correa             |

### Revisión
|Criterio|Comentario |Realizado por|
| --------------- | -------- |-------- |
|`Completa`| |||
|`Consistente`||||
|`Negociable`||||
|`Valiosa`||||
|`Estimable`||||
|`Pequeña`||||
|`Comprobable`||||

---

| **ID**   | HA006                              |
|----------|-------------------------------------|
| **Nombre** | Autenticación Segura               |
| **Descripción** | Como arquitecto del sistema, cuando los usuarios intenten acceder al sistema, dado que quiero proteger los datos sensibles, para garantizar que solo los usuarios autorizados accedan. Esto debe suceder implementando un sistema de autenticación multifactor (MFA) y gestión de roles. |
| **Autor** | Diego Alejandro Correa             |

### Revisión
|Criterio|Comentario |Realizado por|
| --------------- | -------- |-------- |
|`Completa`| |||
|`Consistente`||||
|`Negociable`||||
|`Valiosa`||||
|`Estimable`||||
|`Pequeña`||||
|`Comprobable`||||

---

| **ID**   | HA007                              |
|----------|-------------------------------------|
| **Nombre** | Cifrado de Datos                   |
| **Descripción** | Como arquitecto del sistema, cuando se inicie una comunicación entre usuarios y el sistema, dado que quiero proteger la información en tránsito, para evitar que sea interceptada. Esto debe suceder cifrando todas las comunicaciones mediante TLS. |
| **Autor** | Diego Alejandro Correa             |

### Revisión
|Criterio|Comentario |Realizado por|
| --------------- | -------- |-------- |
|`Completa`| |||
|`Consistente`||||
|`Negociable`||||
|`Valiosa`||||
|`Estimable`||||
|`Pequeña`||||
|`Comprobable`||||

---

| **ID**   | HA008                              |
|----------|-------------------------------------|
| **Nombre** | Protección contra Accesos No Autorizados |
| **Descripción** | Como arquitecto del sistema, cuando haya intentos de acceso fallidos, dado que quiero proteger el sistema de ataques, para evitar accesos no autorizados. Esto debe suceder bloqueando temporalmente el acceso tras tres intentos fallidos y notificando al administrador. |
| **Autor** | Diego Alejandro Correa             |

### Revisión
|Criterio|Comentario |Realizado por|
| --------------- | -------- |-------- |
|`Completa`| |||
|`Consistente`||||
|`Negociable`||||
|`Valiosa`||||
|`Estimable`||||
|`Pequeña`||||
|`Comprobable`||||

---


| **ID**   | HA009                              |
|----------|-------------------------------------|
| **Nombre** | Failover Automático                |
| **Descripción** | Como arquitecto del sistema, cuando una instancia del microservicio de llamadas falle, dado que quiero mantener la continuidad del servicio, para que los usuarios no experimenten interrupciones. Esto debe suceder mediante un sistema de failover automático que redirija las solicitudes a otra instancia. |
| **Autor** | Diego Alejandro Correa             |

### Revisión
|Criterio|Comentario |Realizado por|
| --------------- | -------- |-------- |
|`Completa`| |||
|`Consistente`||||
|`Negociable`||||
|`Valiosa`||||
|`Estimable`||||
|`Pequeña`||||
|`Comprobable`||||

---

| **ID**   | HA010                              |
|----------|-------------------------------------|
| **Nombre** | Recuperación ante Desastres        |
| **Descripción** | Como arquitecto del sistema, cuando ocurra un desastre crítico que afecte la infraestructura, dado que quiero garantizar la continuidad del servicio, para restaurar los servicios y evitar la pérdida de datos. Esto debe suceder utilizando copias de seguridad y replicación de datos para restaurar el sistema en menos de 5 minutos. |
| **Autor** | Diego Alejandro Correa             |

### Revisión
|Criterio|Comentario |Realizado por|
| --------------- | -------- |-------- |
|`Completa`| |||
|`Consistente`||||
|`Negociable`||||
|`Valiosa`||||
|`Estimable`||||
|`Pequeña`||||
|`Comprobable`||||

---

| **ID**   | HA011                              |
|----------|-------------------------------------|
| **Nombre** | Redundancia Activa                 |
| **Descripción** | Como arquitecto del sistema, cuando falle un servidor de base de datos o almacenamiento, dado que quiero evitar interrupciones, para que el sistema continúe funcionando. Esto debe suceder implementando réplicas redundantes para todos los componentes críticos. |
| **Autor** | Diego Alejandro Correa             |

### Revisión
|Criterio|Comentario |Realizado por|
| --------------- | -------- |-------- |
|`Completa`| |||
|`Consistente`||||
|`Negociable`||||
|`Valiosa`||||
|`Estimable`||||
|`Pequeña`||||
|`Comprobable`||||

---

| **ID**   | HA012                               |
|----------|-------------------------------------|
| **Nombre** | Baja Latencia en Respuestas       |
| **Descripción** | Como arquitecto del sistema, cuando los usuarios realizan consultas o envían solicitudes, dado que quiero garantizar una experiencia fluida, para minimizar los tiempos de espera y mejorar la satisfacción del usuario. Esto debe suceder optimizando la infraestructura de red y servidores para asegurar que las respuestas sean devueltas en menos de 1.5 segundos. |
| **Autor** | Daniela Báez Rincón             |

### Revisión
|Criterio|Comentario |Realizado por|
| --------------- | -------- |-------- |
|`Completa`| |||
|`Consistente`||||
|`Negociable`||||
|`Valiosa`||||
|`Estimable`||||
|`Pequeña`||||
|`Comprobable`||||

---

| **ID**   | HA013                               |
|----------|-------------------------------------|
| **Nombre** | Escalabilidad Automática Horizontal       |
| **Descripción** | Como arquitecto del sistema, cuando el tráfico de llamadas o consultas aumenta de manera repentina, dado que quiero que el sistema responda a la demanda sin interrupciones, para mantener el rendimiento y la capacidad de procesamiento. Esto debe suceder escalando automáticamente las instancias de los servicios según la demanda, tanto en la nube como localmente. |
| **Autor** | Daniela Báez Rincón             |

### Revisión
|Criterio|Comentario |Realizado por|
| --------------- | -------- |-------- |
|`Completa`| |||
|`Consistente`||||
|`Negociable`||||
|`Valiosa`||||
|`Estimable`||||
|`Pequeña`||||
|`Comprobable`||||

---

| **ID**   | HA014                               |
|----------|-------------------------------------|
| **Nombre** | Autenticación Robustecida         |
| **Descripción** | Como arquitecto del sistema, cuando los usuarios intenten acceder a los datos sensibles o realizar cambios en su perfil, dado que quiero prevenir accesos no autorizados, para garantizar la seguridad y protección de los datos. Esto debe suceder implementando autenticación multifactor (MFA) en todos los puntos de acceso críticos. |
| **Autor** | Daniela Báez Rincón             |

### Revisión
|Criterio|Comentario |Realizado por|
| --------------- | -------- |-------- |
|`Completa`| |||
|`Consistente`||||
|`Negociable`||||
|`Valiosa`||||
|`Estimable`||||
|`Pequeña`||||
|`Comprobable`||||

---

| **ID**   | HA015                               |
|----------|-------------------------------------|
| **Nombre** | Recuperación Rápida ante Fallos Críticos         |
| **Descripción** | Como arquitecto del sistema, cuando ocurra un fallo severo en la infraestructura, dado que quiero garantizar la continuidad del servicio, para restaurar rápidamente la operación sin pérdida de datos. Esto debe suceder utilizando un sistema de respaldo con failover automático que permita restaurar los servicios en menos de 3 minutos. |
| **Autor** | Daniela Báez Rincón             |

### Revisión
|Criterio|Comentario |Realizado por|
| --------------- | -------- |-------- |
|`Completa`| |||
|`Consistente`||||
|`Negociable`||||
|`Valiosa`||||
|`Estimable`||||
|`Pequeña`||||
|`Comprobable`||||

---

| **ID**   | HA016                               |
|----------|-------------------------------------|
| **Nombre** | Balanceo de Carga Dinámico        |
| **Descripción** | Como arquitecto del sistema, cuando los servidores experimenten una carga elevada, dado que quiero distribuir la carga eficientemente, para evitar sobrecargas y mejorar el tiempo de respuesta del sistema. Esto debe suceder mediante un balanceo de carga dinámico que redistribuya las solicitudes entre servidores activos de manera continua. |
| **Autor** | Daniela Báez Rincón             |

### Revisión
|Criterio|Comentario |Realizado por|
| --------------- | -------- |-------- |
|`Completa`| |||
|`Consistente`||||
|`Negociable`||||
|`Valiosa`||||
|`Estimable`||||
|`Pequeña`||||
|`Comprobable`||||

---

| **ID**   | HA017                               |
|----------|-------------------------------------|
| **Nombre** | Disponibilidad de Servicios Multicanal        |
| **Descripción** | Como arquitecto del sistema, cuando los clientes intenten utilizar los diversos canales de comunicación (teléfono, chatbot, correo), dado que quiero asegurar que todos los canales estén operativos, para ofrecer una experiencia de servicio 24/7. Esto debe suceder implementando monitoreo constante y alertas automáticas para prevenir y corregir caídas en los servicios. |
| **Autor** | Daniela Báez Rincón             |

### Revisión
|Criterio|Comentario |Realizado por|
| --------------- | -------- |-------- |
|`Completa`| |||
|`Consistente`||||
|`Negociable`||||
|`Valiosa`||||
|`Estimable`||||
|`Pequeña`||||
|`Comprobable`||||