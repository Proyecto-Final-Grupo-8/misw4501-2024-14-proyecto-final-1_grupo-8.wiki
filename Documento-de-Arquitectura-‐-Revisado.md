El diseño utiliza un enfoque basado en microservicios, con patrones de balanceo de carga, API Gateway y autoescalado para garantizar la escalabilidad, resiliencia y alta disponibilidad del sistema. El escalado horizontal y la arquitectura distribuida aseguran que el sistema sea flexible y pueda adaptarse a fluctuaciones en la demanda sin comprometer la calidad del servicio. La combinación de estas estrategias asegura un rendimiento eficiente y una experiencia de usuario fluida, incluso durante picos de tráfico o fallos parciales.

Patrones de Arquitectura: Microservicios

* El sistema está organizado en microservicios independientes, lo que permite escalabilidad horizontal, resiliencia y facilidad de mantenimiento. Cada microservicio es responsable de una tarea específica (gestión de llamadas, incidentes, facturación, contratos, usuarios, etc.). Permite el desarrollo y despliegue independiente de cada servicio, lo que facilita la evolución del sistema sin afectar a los demás componentes.

* Balanceo de Carga, Se utilizan balanceadores de carga (CargaLlamadas y CargaIncidentes) para distribuir las solicitudes entrantes entre las instancias de los microservicios, evitando la sobrecarga y asegurando un uso óptimo de los recursos.

* API Gateway, El patrón de API Gateway centraliza las solicitudes provenientes de los usuarios (portal web, app móvil), las gestiona y las distribuye a los microservicios correspondientes. Permite manejar autenticación, enrutar solicitudes, y optimizar la seguridad y la gestión del tráfico. Facilita también la integración con otros servicios.

* Autoescalado, Se implementa un mecanismo de autoescalado que genera nuevas instancias de los microservicios cuando se detectan picos de tráfico, asegurando que el sistema mantenga tiempos de respuesta aceptables y que el sistema responda automáticamente a aumentos en la carga de trabajo, ajustando la cantidad de recursos disponibles según la demanda.


El sistema está diseñado para ser distribuido, con diferentes microservicios que se despliegan en contenedores separados, asegurando resiliencia y escalabilidad en entornos distribuidos. La arquitectura distribuida permite que los componentes del sistema se escalen y desplieguen de manera independiente en diferentes nodos, aumentando la flexibilidad y la capacidad de recuperación.

* Escalabilidad Horizontal: El sistema está diseñado para escalar horizontalmente, añadiendo más instancias de microservicios según la demanda. Esto asegura que pueda manejar grandes volúmenes de tráfico manteniendo un rendimiento óptimo. 

* Alta Disponibilidad: Al contar con múltiples instancias redundantes de cada microservicio, y con balanceadores de carga distribuyendo las solicitudes, se garantiza que el sistema mantenga alta disponibilidad, incluso en caso de fallos parciales. Esto asegura que los usuarios no experimenten interrupciones en el servicio, y que las solicitudes siempre sean atendidas, incluso si uno o varios servicios fallan.

* Resiliencia y Tolerancia a Fallos: La arquitectura emplea múltiples instancias de microservicios y balanceadores de carga, lo que garantiza que el sistema sea resiliente y capaz de manejar fallos parciales, redirigiendo solicitudes a instancias disponibles automáticamente.


![Proyecto Final-Page-2 (4)](https://github.com/user-attachments/assets/68da484a-5118-46e9-847f-602aed8838bd)

### Justificacion:
* Balanceadores de Carga (CargaLlamadas y CargaIncidentes): Los balanceadores son responsables de distribuir las solicitudes de llamadas e incidentes entre las instancias disponibles, evitando sobrecargas en cualquier microservicio. Esto garantiza que el sistema sea capaz de escalar horizontalmente y manejar picos de tráfico. Al distribuir las llamadas entre gestorLlamadas y los incidentes entre gestorIncidentes, el sistema optimiza la utilización de recursos y asegura una respuesta eficiente.

* Sistema Escalable (gestorLlamadas) Las instancias escalables como gestorLlamadas1 y gestorLlamadasN son fundamentales para gestionar grandes volúmenes de solicitudes de llamadas, adaptándose a la demanda. El uso de múltiples instancias permite que el sistema maneje más consultas simultáneas sin comprometer el rendimiento.

* API Gateway: El API Gateway actúa como punto de acceso centralizado para los clientes (portal web, app móvil) y asegura una gestión eficiente de las solicitudes. Centraliza las peticiones y las distribuye a los microservicios adecuados.Filtra, enruta y gestiona las solicitudes a los microservicios como gestorIncidentes, gestorFacturación, gestorContrato, y gestorUsuarios. También gestiona la autenticación a través del microservicio Autenticador.

* Base de Datos: La base de datos central almacena toda la información clave sobre los incidentes, facturación, contratos y usuarios. Al estar separada de los microservicios, permite un acceso rápido y eficiente a los datos por parte de cada componente.

* Componentes dentro del gestorUsuarios: La división en subcomponentes (gestorClientes, gestorAnalistas, gestorEmpresas) facilita la gestión eficiente de la información relacionada con distintos tipos de usuarios y empresas.Cada componente maneja un tipo específico de usuario, lo que mejora la modularidad del sistema y la facilidad de mantenimiento.

* Servicios de Autenticación: La autenticación es un aspecto crítico para garantizar la seguridad del sistema, asegurando que solo los usuarios autorizados puedan acceder a la información y realizar acciones.

* Interacción con Interfaces Externas (PortalWeb y AppMóvil): Los artefactos PortalWeb y AppMóvil son las interfaces que los usuarios finales utilizan para interactuar con el sistema. Estas interfaces están diseñadas para ser accesibles, intuitivas y permitir una integración fluida con los microservicios a través del API Gateway.