

![Proyecto Final-Page-2 (4)](https://github.com/user-attachments/assets/68da484a-5118-46e9-847f-602aed8838bd)

### Justificacion:
* Balanceadores de Carga (CargaLlamadas y CargaIncidentes): Los balanceadores son responsables de distribuir las solicitudes de llamadas e incidentes entre las instancias disponibles, evitando sobrecargas en cualquier microservicio. Esto garantiza que el sistema sea capaz de escalar horizontalmente y manejar picos de tráfico. Al distribuir las llamadas entre gestorLlamadas y los incidentes entre gestorIncidentes, el sistema optimiza la utilización de recursos y asegura una respuesta eficiente.

* Sistema Escalable (gestorLlamadas) Las instancias escalables como gestorLlamadas1 y gestorLlamadasN son fundamentales para gestionar grandes volúmenes de solicitudes de llamadas, adaptándose a la demanda. El uso de múltiples instancias permite que el sistema maneje más consultas simultáneas sin comprometer el rendimiento.

* API Gateway: El API Gateway actúa como punto de acceso centralizado para los clientes (portal web, app móvil) y asegura una gestión eficiente de las solicitudes. Centraliza las peticiones y las distribuye a los microservicios adecuados.Filtra, enruta y gestiona las solicitudes a los microservicios como gestorIncidentes, gestorFacturación, gestorContrato, y gestorUsuarios. También gestiona la autenticación a través del microservicio Autenticador.

* Base de Datos: La base de datos central almacena toda la información clave sobre los incidentes, facturación, contratos y usuarios. Al estar separada de los microservicios, permite un acceso rápido y eficiente a los datos por parte de cada componente.

* Componentes dentro del gestorUsuarios: La división en subcomponentes (gestorClientes, gestorAnalistas, gestorEmpresas) facilita la gestión eficiente de la información relacionada con distintos tipos de usuarios y empresas.Cada componente maneja un tipo específico de usuario, lo que mejora la modularidad del sistema y la facilidad de mantenimiento.

* Servicios de Autenticación: La autenticación es un aspecto crítico para garantizar la seguridad del sistema, asegurando que solo los usuarios autorizados puedan acceder a la información y realizar acciones.

* Interacción con Interfaces Externas (PortalWeb y AppMóvil): Los artefactos PortalWeb y AppMóvil son las interfaces que los usuarios finales utilizan para interactuar con el sistema. Estas interfaces están diseñadas para ser accesibles, intuitivas y permitir una integración fluida con los microservicios a través del API Gateway.