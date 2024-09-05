### **Disponibilidad**

| Escenario                          | Fuente                   | Estímulo                                              | Artefacto                                                     | Respuesta                                                                                   | Medida de la Respuesta                                  | Ambiente              |
|------------------------------------|--------------------------|------------------------------------------------------|---------------------------------------------------------------|---------------------------------------------------------------------------------------------|--------------------------------------------------------|-----------------------|
| **Disponibilidad 24x7**            | Usuario del sistema       | Un usuario intenta acceder al sistema a cualquier hora| API Gateway, microservicios esenciales (gestor de llamadas, gestor de incidentes)            | El sistema debe estar disponible y responder a las solicitudes del usuario                  | Disponibilidad del 99.99% durante el año                | Operación normal      |
| **Tiempo de Inactividad Permitido**| Fallo crítico             | Ocurre un fallo crítico en el servidor                | API Gateway, microservicios                                    | El sistema debe recuperar los servicios en menos de 5 minutos                               | Tiempo de recuperación ≤ 5 minutos                     | Recuperación ante fallos|
| **Resiliencia ante Fallos**        | Fallo en microservicio    | Instancia del gestor de llamadas falla                | Microservicios, balanceador de carga                           | Las solicitudes deben ser redirigidas automáticamente a otras instancias sin interrupciones | No debe haber pérdida de solicitudes, conmutación < 1 min| Fallo de componente crítico |

---

### **Escalabilidad**

| Escenario                          | Fuente                   | Estímulo                                              | Artefacto                                                     | Respuesta                                                                                   | Medida de la Respuesta                                  | Ambiente              |
|------------------------------------|--------------------------|------------------------------------------------------|---------------------------------------------------------------|---------------------------------------------------------------------------------------------|--------------------------------------------------------|-----------------------|
| **Autoescalado**                   | Aumento de tráfico       | Se reciben más de 100 llamadas por minuto             | Microservicios de llamadas, balanceador de carga               | El sistema debe escalar automáticamente para manejar la carga                               | Escalado automático, tiempo de respuesta < 500 ms       | Pico de tráfico       |
| **Escalabilidad Horizontal/Vertical**| Administrador del sistema| Se solicita añadir más instancias                     | Microservicios (gestor de llamadas, gestor de incidentes)       | Añadir instancias del microservicio sin afectar los demás componentes                        | Tiempo para añadir instancia < 5 minutos               | Operación normal o preconfiguración|

---

### **Seguridad**

| Escenario                          | Fuente                   | Estímulo                                              | Artefacto                                                     | Respuesta                                                                                   | Medida de la Respuesta                                  | Ambiente              |
|------------------------------------|--------------------------|------------------------------------------------------|---------------------------------------------------------------|---------------------------------------------------------------------------------------------|--------------------------------------------------------|-----------------------|
| **Autenticación Segura**           | Usuario                  | El usuario introduce sus credenciales                 | Servicio de autenticación y control de acceso                  | Validar credenciales utilizando MFA y asignar roles                                         | 100% de accesos autenticados mediante MFA              | Operación normal      |
| **Cifrado de Datos**               | Sistema                  | Se inicia comunicación entre cliente y servidor       | Canales de comunicación (API Gateway, microservicios)          | La información debe estar cifrada utilizando TLS                                            | 100% de los datos cifrados en tránsito                 | Operación normal      |
| **Protección contra Accesos No Autorizados**| Usuario malintencionado| Se intentan múltiples accesos fallidos               | Módulo de autenticación y registro de acceso                   | Bloquear acceso después de tres intentos fallidos y generar alerta al administrador          | 100% de accesos no autorizados bloqueados y notificados| Intentos no autorizados|

---

### **Recuperación ante Fallos**

| Escenario                          | Fuente                   | Estímulo                                              | Artefacto                                                     | Respuesta                                                                                   | Medida de la Respuesta                                  | Ambiente              |
|------------------------------------|--------------------------|------------------------------------------------------|---------------------------------------------------------------|---------------------------------------------------------------------------------------------|--------------------------------------------------------|-----------------------|
| **Failover Automático**            | Fallo en microservicio    | Una instancia del microservicio de llamadas falla     | Balanceador de carga y microservicios                          | Redirigir automáticamente las solicitudes a otra instancia sin interrupciones visibles       | Conmutación < 1 minuto                                 | Fallo de microservicio|
| **Recuperación ante Desastres**    | Desastre en infraestructura| Evento crítico provoca caída del sistema             | API Gateway, microservicios, bases de datos                   | Recuperar servicios utilizando copias de seguridad y replicación de datos en menos de 5 min  | Restauración < 5 min, pérdida de datos < 1 min         | Desastre crítico      |
| **Redundancia Activa**             | Fallo en servidor         | Falla en servidor de base de datos o almacenamiento   | Bases de datos, almacenamiento de archivos                     | Continuar operando con réplicas redundantes sin pérdida de datos ni interrupciones de servicio| Servicio sin interrupciones ni pérdida de datos en el 100% de fallos simulados| Operación bajo fallo|


