## Arquitectura General del sistema

### Estilo de Arquitectura: Microservicios
El estilo de arquitectura basado en microservicios ha sido elegido debido a varias razones clave:
 
* Escalabilidad:
Cada microservicio puede ser escalado de manera independiente según la demanda. Esto es esencial en un proyecto como ABCall, donde diferentes servicios (como gestorLlamadas, gestorCorreos, gestorFacturacion) pueden tener demandas variables en función de la carga de trabajo de los clientes.

* Desarrollo y Despliegue Independiente:
Los microservicios pueden ser desarrollados, desplegados y mantenidos de forma independiente, lo cual reduce el tiempo de inactividad y permite actualizaciones más ágiles. Esto es especialmente beneficioso para ABCall, donde la mejora continua y la adaptación rápida son fundamentales.

* Resiliencia:
En un entorno de microservicios, si uno de los servicios falla, los otros pueden continuar funcionando, lo que aumenta la resiliencia del sistema. Esto es vital para un sistema que maneja procesos críticos como la atención al cliente.

* Alineación con los Principios SOLID:
Los microservicios permiten aplicar principios de diseño SOLID, como la responsabilidad única (Single Responsibility Principle), al separar las funcionalidades en servicios independientes, lo que mejora la mantenibilidad y la claridad del sistema.

### Patrón de Arquitectura: API Gateway
El patrón de API Gateway se justifica en el contexto del diseño de la arquitectura por:

* Punto Central de Control:
El API Gateway actúa como un único punto de entrada para todas las solicitudes externas, simplificando el manejo de la autenticación, el enrutamiento, y la agregación de servicios. Esto reduce la complejidad en los clientes (appMovil, portalWeb) y mejora la seguridad del sistema.

* Gestión de la Comunicación:
El API Gateway centraliza la comunicación entre los clientes y los microservicios, permitiendo la implementación de políticas de comunicación como el balanceo de carga, el rate limiting y la gestión de circuit breakers, lo cual es crucial para mantener la estabilidad del sistema en ABCall.

* Simplificación del Cliente:
Al utilizar un API Gateway, se simplifican las llamadas desde los clientes (como la appMovil o el portalWeb), ya que no necesitan conocer la ubicación o el detalle de cada microservicio. Esto facilita la interacción con el sistema y mejora la experiencia del usuario.

* Adaptabilidad:
El API Gateway permite transformar las solicitudes y respuestas, adaptándolas a diferentes necesidades de los clientes, lo que ofrece flexibilidad para manejar múltiples versiones de APIs o realizar integraciones con otros sistemas de manera eficiente.


El sistema está diseñado para ser distribuido, con diferentes microservicios que se despliegan en contenedores separados, asegurando resiliencia y escalabilidad en entornos distribuidos. La arquitectura distribuida permite que los componentes del sistema se escalen y desplieguen de manera independiente en diferentes nodos, aumentando la flexibilidad y la capacidad de recuperación.

* Escalabilidad Horizontal: El sistema está diseñado para escalar horizontalmente, añadiendo más instancias de microservicios según la demanda. Esto asegura que pueda manejar grandes volúmenes de tráfico manteniendo un rendimiento óptimo. 

* Alta Disponibilidad: Al contar con múltiples instancias redundantes de cada microservicio, y con balanceadores de carga distribuyendo las solicitudes, se garantiza que el sistema mantenga alta disponibilidad, incluso en caso de fallos parciales. Esto asegura que los usuarios no experimenten interrupciones en el servicio, y que las solicitudes siempre sean atendidas, incluso si uno o varios servicios fallan.

* Resiliencia y Tolerancia a Fallos: La arquitectura emplea múltiples instancias de microservicios y balanceadores de carga, lo que garantiza que el sistema sea resiliente y capaz de manejar fallos parciales, redirigiendo solicitudes a instancias disponibles automáticamente.

## Vista Funcional
![Proyecto Final-Page-2 (4)](https://github.com/user-attachments/assets/68da484a-5118-46e9-847f-602aed8838bd)

### Justificacion:
* Balanceadores de Carga (CargaLlamadas y CargaIncidentes): Los balanceadores son responsables de distribuir las solicitudes de llamadas e incidentes entre las instancias disponibles, evitando sobrecargas en cualquier microservicio. Esto garantiza que el sistema sea capaz de escalar horizontalmente y manejar picos de tráfico. Al distribuir las llamadas entre gestorLlamadas y los incidentes entre gestorIncidentes, el sistema optimiza la utilización de recursos y asegura una respuesta eficiente.

* Sistema Escalable (gestorLlamadas) Las instancias escalables como gestorLlamadas1 y gestorLlamadasN son fundamentales para gestionar grandes volúmenes de solicitudes de llamadas, adaptándose a la demanda. El uso de múltiples instancias permite que el sistema maneje más consultas simultáneas sin comprometer el rendimiento.

* API Gateway: El API Gateway actúa como punto de acceso centralizado para los clientes (portal web, app móvil) y asegura una gestión eficiente de las solicitudes. Centraliza las peticiones y las distribuye a los microservicios adecuados.Filtra, enruta y gestiona las solicitudes a los microservicios como gestorIncidentes, gestorFacturación, gestorContrato, y gestorUsuarios. También gestiona la autenticación a través del microservicio Autenticador.

* Base de Datos: La base de datos central almacena toda la información clave sobre los incidentes, facturación, contratos y usuarios. Al estar separada de los microservicios, permite un acceso rápido y eficiente a los datos por parte de cada componente.

* Componentes dentro del gestorUsuarios: La división en subcomponentes (gestorClientes, gestorAnalistas, gestorEmpresas) facilita la gestión eficiente de la información relacionada con distintos tipos de usuarios y empresas.Cada componente maneja un tipo específico de usuario, lo que mejora la modularidad del sistema y la facilidad de mantenimiento.

* Servicios de Autenticación: La autenticación es un aspecto crítico para garantizar la seguridad del sistema, asegurando que solo los usuarios autorizados puedan acceder a la información y realizar acciones.

* Interacción con Interfaces Externas (PortalWeb y AppMóvil): Los artefactos PortalWeb y AppMóvil son las interfaces que los usuarios finales utilizan para interactuar con el sistema. Estas interfaces están diseñadas para ser accesibles, intuitivas y permitir una integración fluida con los microservicios a través del API Gateway.


* La decisión de dividir las funcionalidades del sistema en microservicios permite escalabilidad, resiliencia y un despliegue independiente de cada componente. ABCall maneja servicios críticos, como la gestión de llamadas, correos y facturación, lo que justifica la necesidad de microservicios independientes, donde cada uno se puede actualizar, mantener y escalar sin afectar al sistema global. Esto es especialmente útil para gestionar la carga de trabajo variable en componentes como "gestorLlamadas" y "gestorCorreos".

* Uso de un API Gateway El API Gateway centraliza todas las comunicaciones entre los artefactos frontales (app móvil y portal web) y los microservicios en el backend. Esta decisión arquitectónica tiene los siguientes beneficios:

  * Seguridad y control: El API Gateway gestiona la autenticación y autorización, asegurando que solo los usuarios autorizados accedan a los microservicios.
  * Simplificación del cliente: Los usuarios (app móvil y portal web) interactúan con un único punto de entrada, sin necesidad de conocer la ubicación o estructura de los microservicios, lo que simplifica las llamadas desde las interfaces y optimiza el tráfico.

  * Balanceo de carga y manejo de tráfico: Permite distribuir las solicitudes de manera eficiente entre los diferentes microservicios y puede manejar situaciones de alta concurrencia.


El desacoplamiento facilita la flexibilidad y la evolución del sistema, permitiendo a ABCall agregar o modificar servicios sin afectar el sistema completo.

  * Tolerancia a fallos y resiliencia: Si un servicio está temporalmente inactivo o saturado, las solicitudes se encolan y se procesan cuando el servicio esté disponible. Esto evita la pérdida de datos o fallos en la experiencia del usuario.
  * Procesamiento asíncrono: Algunas operaciones, como la creación de incidentes o la facturación, pueden manejarse de manera asíncrona. Las colas permiten que estas operaciones no bloqueen el flujo del sistema, mejorando el rendimiento.
  * Escalabilidad: Las colas permiten que el sistema maneje picos de tráfico, distribuyendo las solicitudes a lo largo del tiempo y evitando la sobrecarga de los microservicios.

* Uso de artefactos independientes para app móvil y portal web: El sistema distingue entre las interfaces de usuario, representadas como artefactos separados: appMóvil y portalWeb. Esta separación asegura que:
  * Independencia de plataforma: Las interacciones desde la app móvil y el portal web están desacopladas, permitiendo diferentes tecnologías o versiones de cliente sin afectar el backend.
  * Experiencia de usuario específica: Cada interfaz está optimizada para el tipo de dispositivo en el que corre, ya sea una aplicación móvil o un sitio web, mejorando la usabilidad y experiencia del cliente.


# Backend

![Proyecto Final-Page-2](https://github.com/user-attachments/assets/03ab19ad-641d-4c97-9fbd-4af2de9fa672)

1. **Desacoplamiento de Funcionalidades**
   Cada funcionalidad principal del sistema (gestión de llamadas, correos, incidentes, facturación, contratos y clientes) está separada en su propio microservicio. Esto permite que cada servicio sea desarrollado, desplegado y escalado de manera independiente, lo que facilita su mantenimiento y futuras mejoras.

2. **Escalabilidad y Rendimiento**
   Al dividir las funcionalidades, los microservicios pueden ser escalados de forma independiente según la demanda. Por ejemplo, el gestor de llamadas (que podría recibir más tráfico en momentos pico) puede ser escalado sin necesidad de afectar o modificar otros servicios como el gestor de facturación o contratos. Esto garantiza un uso más eficiente de los recursos del sistema.

3. **Resiliencia**
   La arquitectura basada en microservicios permite que un fallo en uno de ellos no afecte a todo el sistema. Cada servicio puede ser reiniciado o solucionado de manera aislada, reduciendo el impacto en los usuarios y mejorando la disponibilidad del sistema en su conjunto.

4. **Flexibilidad en la Integración**
   Esta arquitectura facilita la integración de nuevas tecnologías o la actualización de componentes. Por ejemplo, se pueden mejorar los algoritmos de inteligencia artificial para el análisis de correos en el **gestor de correos**, sin afectar otros microservicios, como el **gestor de llamadas** o **gestor de incidentes**.

### Comunicación entre Microservicios

La comunicación entre los microservicios se realiza a través de APIs RESTful y mensajería asíncrona mediante colas de mensajes (RabbitMQ). Las razones detrás de esta decisión incluyen:

1. **APIs RESTful**
   Las APIs RESTful permiten una interacción síncrona entre servicios cuando es necesario. Esta elección es estándar en la mayoría de sistemas distribuidos y facilita la interoperabilidad entre distintos servicios y plataformas.

2. **Mensajería Asíncrona**
   Se utiliza para operaciones que no requieren una respuesta inmediata, mejorando el rendimiento general del sistema al evitar bloqueos. RabbitMQ gestiona estas comunicaciones, asegurando la entrega de mensajes incluso si uno de los microservicios no está disponible temporalmente.


#Frontend

![Proyecto Final-Page-2 (1)](https://github.com/user-attachments/assets/6e382dc4-bca0-4e6b-8c38-ceb3d4119999)


El frontend de ABCall está diseñado para ser intuitivo y accesible tanto en dispositivos móviles como en navegadores web. A continuación, se explican los motivos de las decisiones técnicas adoptadas:

## Aplicación Móvil (appMovil)

1. **Optimización para Experiencia de Usuario**
   La aplicación móvil de ABCall ofrece una interfaz amigable y responsiva para que los clientes puedan interactuar con el sistema de manera eficiente. Permite a los clientes gestionar sus solicitudes, consultar el estado de sus incidentes y recibir notificaciones en tiempo real, todo desde la comodidad de su dispositivo móvil.

2. **Acceso Offline**
   Se incluye funcionalidad para que ciertas características de la aplicación estén disponibles sin conexión, como la revisión del historial de incidentes o llamadas, lo que mejora la experiencia del usuario en áreas con conectividad limitada.

3. **Uso de Notificaciones Push**
   Se implementan notificaciones push para alertar a los clientes sobre actualizaciones importantes en sus solicitudes o incidentes abiertos. Esto asegura que los clientes estén siempre informados sin necesidad de abrir la aplicación.

### Aplicación Web

1. **Accesibilidad desde Cualquier Dispositivo**
   La versión web de la plataforma ofrece una experiencia similar a la aplicación móvil, pero adaptada para funcionar en navegadores modernos. La accesibilidad es clave para permitir que los clientes puedan gestionar sus solicitudes desde cualquier lugar y dispositivo, ya sea un teléfono, una tablet o un computador de escritorio.

2. **Modularidad y Flexibilidad**
   El frontend está construido de manera modular, permitiendo añadir nuevas funcionalidades sin afectar el rendimiento ni la estabilidad del sistema. Esto facilita la evolución de la plataforma conforme las necesidades de los clientes crecen.

3. **Rendimiento Optimizado**
   Se emplean técnicas como la carga diferida de componentes (lazy loading) y la minimización de archivos estáticos para garantizar que la plataforma web sea rápida, incluso en conexiones lentas. Esto es esencial para brindar una experiencia de usuario óptima.


## Vista Despliegue
![Proyecto Final-Page-2 (7)](https://github.com/user-attachments/assets/dfb89448-0d9a-4f5a-ae1b-5c3a9908bdc4)


### Justificación de decisiones
* Microservicios distribuidos en contenedores: El uso de microservicios y su despliegue en contenedores proporciona una infraestructura flexible, escalable y fácil de gestionar. Cada contenedor encapsula un servicio independiente, lo que permite:

  * Escalabilidad: Cada servicio puede escalarse de manera independiente según las demandas del sistema. Por ejemplo, servicios como "gestorLlamadas" o "gestorCorreos" pueden tener más réplicas si la carga de trabajo lo requiere, mientras que otros servicios pueden permanecer en menor escala.

  * Aislamiento: Los contenedores proporcionan un entorno aislado para cada servicio, lo que minimiza el impacto de errores o fallos en un servicio sobre el resto del sistema.

  * Facilidad de despliegue y actualización: Los contenedores permiten realizar actualizaciones y despliegues más rápidos y eficientes, sin afectar a otros componentes del sistema. Esto es particularmente importante en un entorno en el que las actualizaciones deben ser continuas.

* Uso de la nube para los microservicios:  Se sugiere que los servicios se despliegan en la nube, lo cual es ideal para garantizar la disponibilidad y escalabilidad del sistema. Algunos beneficios clave de esta decisión incluyen:

  * Elasticidad: La infraestructura en la nube permite que los recursos se ajusten dinámicamente a las necesidades del sistema.
  * Disponibilidad global: Al estar en la nube, los servicios pueden desplegarse en múltiples regiones geográficas, mejorando la latencia y proporcionando alta disponibilidad para los clientes de diferentes zonas.
  * Reducción de costos: Los servicios en la nube permiten pagar por los recursos utilizados, lo que ofrece flexibilidad para adaptarse a las cargas de trabajo sin incurrir en grandes costos fijos.

* Despliegue de los microservicios en contenedores específicos: Cada servicio está desplegado en su propio contenedor, como se ve en la estructura modular del diagrama. Los microservicios dentro de cada contenedor gestionan funcionalidades específicas del negocio, 
  
* Se justifica su despliegue en contenedores separados para que las colas y el procesamiento de incidentes puedan gestionarse de forma independiente, permitiendo una mayor tolerancia a fallos y un manejo eficiente de la carga asíncrona.

* Uso de TCP/IP para la comunicación
  El uso de TCP/IP como protocolo de comunicación entre contenedores garantiza una comunicación eficiente y confiable entre los servicios distribuidos en la nube. 

  * TCP/IP es adecuado para garantizar que los datos se transmiten de manera confiable entre los servicios, asegurando que las transacciones críticas (como las relacionadas con facturación o incidentes) se completen con éxito.

  * TCP/IP es un estándar ampliamente soportado, lo que facilita la integración de los servicios tanto dentro del entorno de ABCall como con sistemas externos.

## Vista de Información
![Diagrama3](https://github.com/user-attachments/assets/76c70e86-e2d8-4059-92b6-f6af6c4e1bd5)

### Justificación de decisiones

* Entidad principal: Contrato, El Contrato es la entidad central del sistema, ya que representa la relación formal entre ABCall y sus clientes. Un contrato contiene información clave como:

  * Fechas de inicio y cierre**: Estas permiten controlar la vigencia del servicio prestado al cliente.
  * Estado del contrato**: Esta propiedad maneja un valor de una enumeración (Estado), que define si el contrato está activo, inactivo o cancelado, lo cual es esencial para el manejo de la lógica de negocio, como la facturación y los servicios asociados.
  * Relación con ClienteABC**: Cada contrato está asociado a un ClienteABC, que representa la entidad que contrata los servicios. Esta relación es crucial para identificar qué clientes están vinculados a qué servicios y acuerdos.

* Entidad ClienteABC: El ClienteABC representa a los clientes que utilizan los servicios de ABCall. La entidad contiene información personal y de contacto, como correo, teléfono, y contraseña, lo cual es esencial para la autenticación y gestión de las cuentas de clientes. Esta clase es fundamental para modelar el acceso al sistema y personalizar las experiencias de los clientes según sus características.

* Plan y Tarifa: La relación entre Contrato y Plan permite definir qué tipo de plan o servicio ha contratado un cliente, así como sus fechas de vigencia y cierre. Esto es importante porque:

  * Planes personalizados: Cada contrato puede tener asociado un plan diferente, con costos y características únicas que se reflejan en los servicios proporcionados.
  * Tarifas: A través de la relación con Tarifa, se puede definir el valor monetario que representa cada contrato, vinculado al canal utilizado. Esto permite que ABCall calcule los costos asociados según el canal de comunicación preferido (llamadas, correos, etc.), lo cual es esencial para el modelo de negocio basado en facturación variable.

* Manejo de Incidentes: La entidad Incidente modela la gestión de problemas y solicitudes realizadas por los clientes. Este es un componente clave del sistema, ya que ABCall se enfoca en gestionar incidentes de clientes. Cada incidente tiene:

  * Un cliente asociado (clienteId): Define qué cliente reportó el incidente.
  * Un asesor asociado (asesorId): Un asesor maneja la solución del incidente, lo que permite rastrear quién está a cargo de cada solicitud.
  * Un estado definido por la enumeración EstadoIncidente**: Este atributo gestiona el ciclo de vida del incidente (Activo, Escalado, Cancelado, etc.), asegurando que se realicen los procedimientos necesarios para la solución.
  * Historial de incidentes (HistorialIncidente): Esta relación es importante para realizar un seguimiento de los cambios y las acciones tomadas sobre el incidente, lo que es esencial para auditoría y evaluación del desempeño.

* Tipificación de incidentes: TipoIncidente define las categorías en las que se pueden clasificar los incidentes, proporcionando una estructura clara para la resolución y priorización. Además, la relación con el Asesor permite asignar responsabilidades específicas según la tipificación del incidente. La clasificación de incidentes es crucial para la gestión eficiente del flujo de trabajo y la asignación de recursos.

* Oportunidad de negocio: La clase OportunidadNegocio representa posibles oportunidades que ABCall puede identificar en función de la interacción con sus clientes, como la ampliación de contratos o la venta de servicios adicionales. Esta entidad está relacionada con los UsuariosCliente para definir qué usuarios han generado oportunidades de negocio, lo cual es útil para los procesos de ventas y marketing de la empresa.

* UsuarioCliente: UsuarioCliente es una clase que representa a los usuarios finales que interactúan con los servicios de ABCall en nombre del ClienteABC. Esta distinción permite que diferentes usuarios dentro de una organización cliente puedan realizar diferentes solicitudes o gestionar los contratos y servicios de manera independiente.

## Base de Datos y Estrategia de replicacion

* Centralización de Datos:  Al tener una base de datos general, todos los datos se almacenan en un único lugar, lo que facilita la gestión y el mantenimiento de los datos. Esto simplifica el acceso y la administración de los mismos, proporcionando una visión centralizada del estado del sistema, esto es crucial para los servicios de facturación, contratos, clientes, y usuarios, donde los datos deben ser consistentes y accesibles de manera eficiente por varios microservicios.

* Esquemas Específicos por Microservicio: Al definir un esquema específico para cada microservicio, se mantiene el aislamiento lógico de los datos pertenecientes a cada servicio. Esto asegura que cada microservicio tenga un control claro sobre sus propios datos, sin interferir con otros microservicios, lo que sigue el principio de responsabilidad única. El gestorFacturación puede tener su propio esquema que almacene las facturas y registros financieros, mientras que el gestorClientes tiene un esquema separado que almacena la información de los clientes. Esto evita conflictos y asegura que cada microservicio pueda evolucionar su base de datos de manera independiente sin afectar a otros.

* Escalabilidad y Rendimiento: Al utilizar esquemas específicos, es posible optimizar las consultas y operaciones para cada microservicio según sus necesidades particulares. Esto mejora el rendimiento general, ya que se pueden implementar índices, restricciones y optimizaciones específicas para los datos que maneja cada microservicio. Los microservicios que tienen operaciones intensivas en lectura, como el gestorClientes, pueden optimizar su esquema para lecturas rápidas, mientras que servicios con operaciones intensivas en escritura, como el gestorFacturación, pueden priorizar la eficiencia en escritura y el manejo de transacciones.

* Mantenimiento y Consistencia: Una base de datos centralizada pero con esquemas separados facilita la gestión de consistencia de los datos y permite realizar tareas de mantenimiento de manera más eficiente. Las tareas de copia de seguridad, restauración y replicación pueden enfocarse en partes específicas de la base de datos. Esto también facilita el monitoreo de la integridad de los datos y permite establecer reglas de integridad referencial específicas dentro de cada esquema, minimizando el riesgo de corrupción de datos.
Flexibilidad para la Replicación y Backup:

Al tener una base de datos central con esquemas separados, es posible aplicar estrategias de replicación selectivas, replicando solo los esquemas que son críticos o tienen un alto volumen de operaciones.

![Proyecto Final-Page-1 (5)](https://github.com/user-attachments/assets/88d8b08a-06ab-4117-aa70-78708776d459)

# Justificación 
* Componentes de Base de Datos y Base de Datos (Replica): El uso de una base de datos principal y una base de datos réplica asegura alta disponibilidad y resiliencia de los datos. Este enfoque es común en sistemas que manejan grandes volúmenes de información crítica, como ABCall.

  * Consistencia de Datos: La base de datos principal gestiona las operaciones en tiempo real, mientras que la réplica mantiene una copia sincronizada. Esto asegura que, en caso de que la base de datos principal falle o se vea comprometida, la réplica pueda asumir la operación sin pérdida de datos.
  * Rendimiento: La base de datos réplica también puede servir como un medio para distribuir la carga de lectura, mejorando el rendimiento general del sistema.

* Componente Sincronizador: El sincronizador es el responsable de garantizar que los datos entre la base de datos principal y la réplica se mantengan sincronizados en todo momento.
  * Prevención de Inconsistencias: Dado que los microservicios en ABCall necesitan acceso a datos precisos y consistentes, el sincronizador garantiza que cualquier cambio en la base de datos principal se replique correctamente y sin errores en la base de datos réplica.

  * Desempeño en Alta Carga: El sincronizador asegura que la replicación de datos ocurra de manera eficiente y asíncrona, reduciendo el impacto en el rendimiento durante los momentos de alta carga.

* Copia de Registros: La copia de registros asegura que los datos críticos (como los registros de transacciones, incidentes y facturación) se repliquen de manera confiable entre la base de datos principal y la réplica.

  * Resiliencia: Este enfoque refuerza la capacidad de recuperación del sistema, ya que asegura que haya copias de respaldo de los datos en caso de fallos o pérdidas de integridad en la base de datos principal.

  * Alta Disponibilidad: Al mantener copias sincronizadas, se asegura que los datos siempre estén disponibles para los usuarios o los microservicios, minimizando el tiempo de inactividad.

![Proyecto Final-Page-1 (6)](https://github.com/user-attachments/assets/63e5b955-16bd-420f-9dca-a21e128ee6fa)

# Justificación 
* Uso de Nodos Diferentes para la Base de Datos y la Réplica: Colocar la base de datos principal y la base de datos réplica en nodos diferentes dentro de la nube es una decisión clave para garantizar la disponibilidad y la resiliencia del sistema.
  * Tolerancia a Fallos: Al distribuir las bases de datos en nodos separados, el sistema garantiza que si uno de los nodos falla, la réplica pueda seguir operando en el nodo alternativo. Esto minimiza la pérdida de datos y asegura una rápida recuperación.

  * Aislamiento de Componentes: Esta separación también asegura que los fallos en uno de los nodos no afecten al otro, lo que mejora la confiabilidad del sistema.

* Sincronización de Datos a través de TCP/IP: La comunicación entre los nodos mediante TCP/IP asegura una transmisión de datos confiable y eficiente.
  * Confiabilidad: TCP/IP es un protocolo estándar y altamente confiable que asegura que los datos se transfieran correctamente entre los nodos, minimizando la pérdida de paquetes y asegurando que las bases de datos se mantengan en sincronía.
  * Escalabilidad: TCP/IP facilita la escalabilidad del sistema al permitir que nuevos nodos o servicios se conecten fácilmente a la red existente sin interrumpir el flujo de datos.

* Componente Sincronizador dentro de un Nodo Propio: El componente Sincronizador está desplegado en el mismo nodo que la base de datos principal, asegurando que la sincronización ocurra de manera rápida y eficiente.
  * Baja Latencia: Al estar en el mismo nodo que la base de datos principal, el sincronizador puede aplicar cambios con baja latencia, mejorando la velocidad de la replicación.

  * Aislamiento del Sincronizador: Si bien está en el mismo nodo, el sincronizador opera como un componente separado, lo que le permite manejar las operaciones de replicación sin interferir en el funcionamiento normal de la base de datos.

 * Sistema Microservicios ABCall: El sistema de microservicios de ABCall se despliega en un nodo separado, lo que asegura que los microservicios y las bases de datos puedan escalar de manera independiente.

  * Escalabilidad Independiente: Al mantener los microservicios en un nodo separado, el sistema puede escalar los servicios según la demanda sin verse afectado por las operaciones de las bases de datos.