# Entregables del Análisis del Experimento de Seguridad

| Entregable                        | Estado                          | Comentarios                                                                                  |
|-----------------------------------|---------------------------------|----------------------------------------------------------------------------------------------|
| Prueba de Autenticación y Autorización | Realizado                       | El sistema respondió adecuadamente en la mayoría de los casos. Algunos detalles requieren aclaración. |
| Validación de usuarios autenticados y autorizados | Realizado                       | Los usuarios autorizados accedieron correctamente, pero hay dudas sobre la gestión de roles. |
| Manejo de errores para usuarios no autenticados o no autorizados | Realizado                       | Los errores 401 y 403 se emitieron adecuadamente, pero el tiempo de respuesta fue inconsistente. |
| Registro de solicitudes y validación de tokens JWT | Realizado                       | Los tokens fueron validados, pero se necesita ajustar la configuración del sistema de registro. |
| Implementación de pruebas con Postman/Curl | Realizado                       | Las pruebas fueron ejecutadas, aunque algunos casos límite no han sido completamente analizados. |
| Verificación de seguridad en las diferentes capas (Autenticación, Lógica de Negocio, Acceso a Datos) | Realizado parcialmente             | La integración entre las capas fue exitosa, pero la verificación de permisos requiere un análisis más profundo. |
| Validación del flujo de autenticación y autorización | Realizado                       | Se identificaron posibles vulnerabilidades menores en la expiración de tokens. |
| Revisión de los patrones de arquitectura asociados | En progreso                     | Se deben aclarar los detalles sobre la implementación del patrón de Autenticación y Autorización. |
| Revisión de la integridad del JWT y verificación de permisos | Realizado parcialmente           | La verificación de permisos fue efectiva, pero se encontraron algunos problemas de sincronización. |
| Esfuerzo Estimado del Experimento (20 horas) | Completado                       | Se realizó dentro del tiempo estimado, pero se requiere tiempo adicional para el análisis final. |
