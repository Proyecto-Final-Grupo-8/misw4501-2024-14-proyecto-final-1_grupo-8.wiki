# Análisis del Experimento de Seguridad


La hipótesis de diseño en la que se ha estado trabajando hasta ahora ha demostrado cumplir con las expectativas planteadas, lo que indica que el sistema de autenticación y autorización está funcionando como se esperaba. Los resultados preliminares muestran un rendimiento satisfactorio en la validación de permisos y acceso a los recursos protegidos, además de un manejo adecuado de los usuarios no autorizados.

Como próximos pasos, se busca integrar este experimento con los demás que ya han sido realizados, para consolidar un análisis más robusto y garantizar que el comportamiento del sistema sea válido y consistente en todos los casos posibles. Esta integración permitirá verificar que el sistema mantenga su integridad incluso bajo distintas cargas de trabajo y escenarios complejos.

Dentro de esta fase de integración, se proponen las siguientes acciones clave:

Diferenciación de la información disponible: Se debe implementar un sistema que permita mostrar o restringir la información basada en el tipo de usuario que inicia sesión. Esto asegura que cada usuario acceda solo a los datos y recursos que le corresponden según su rol, mejorando la seguridad y control de acceso.

Desacoplamiento del componente de integración: Para garantizar una mayor escalabilidad y flexibilidad en la arquitectura, el componente de integración será desacoplado y rediseñado para funcionar como un microservicio independiente. Esto facilitará el mantenimiento y permitirá su despliegue y administración de manera aislada del resto de los servicios, aumentando la eficiencia y la capacidad de respuesta del sistema.

# Entregables del Experimento de Seguridad

| Entregable                                                                   | Estado            | Comentarios                                                                                   |
|------------------------------------------------------------------------------|-------------------|-----------------------------------------------------------------------------------------------|
| Creación de microservicios y base de datos                                   | Realizado         | Los microservicios y la base de datos fueron implementados correctamente, pero requieren pruebas adicionales. |
| Desarrollo de scripts de prueba de carga utilizando JMeter                   | Pendiente         | Los scripts fueron creados y ejecutados, aunque se deben optimizar para reflejar mejor las condiciones reales de uso. |
| Configuración de despliegue en AWS con imágenes de Docker de los microservicios | Realizado         | El despliegue fue exitoso, pero la configuración de escalabilidad necesita ajustes.            |
| Pruebas de validación de información y disponibilidad de los servicios        | Pendiente         | Las pruebas se estan realizando junto con los de mas experiemntos.       |
| Análisis de resultados y ajustes en la arquitectura según el comportamiento bajo carga | En progreso       | El análisis está en curso, se esperan ajustes significativos en la arquitectura para mejorar el rendimiento bajo carga. |


