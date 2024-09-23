## Arquitectura General del sistema
> **Nota:** Este diseño de arquitectura es la base para la implementación de patrones y estrategias, que son detalladas en las otras secciones incluyendo, las hipótesis y planes de prueba.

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



## Vista Funcional
![Diagrama1](https://github.com/user-attachments/assets/79a15ded-bbb4-4d26-bd68-2b259a301b67)

### Justificación de decisiones
* La decisión de dividir las funcionalidades del sistema en microservicios permite escalabilidad, resiliencia y un despliegue independiente de cada componente. ABCall maneja servicios críticos, como la gestión de llamadas, correos y facturación, lo que justifica la necesidad de microservicios independientes, donde cada uno se puede actualizar, mantener y escalar sin afectar al sistema global. Esto es especialmente útil para gestionar la carga de trabajo variable en componentes como "gestorLlamadas" y "gestorCorreos".

* Uso de un API Gateway El API Gateway centraliza todas las comunicaciones entre los artefactos frontales (app móvil y portal web) y los microservicios en el backend. Esta decisión arquitectónica tiene los siguientes beneficios:

  * Seguridad y control: El API Gateway gestiona la autenticación y autorización, asegurando que solo los usuarios autorizados accedan a los microservicios.
  * Simplificación del cliente: Los usuarios (app móvil y portal web) interactúan con un único punto de entrada, sin necesidad de conocer la ubicación o estructura de los microservicios, lo que simplifica las llamadas desde las interfaces y optimiza el tráfico.

  * Balanceo de carga y manejo de tráfico: Permite distribuir las solicitudes de manera eficiente entre los diferentes microservicios y puede manejar situaciones de alta concurrencia.


* Desacoplamiento de servicios por dominios de negocio: Los microservicios están diseñados y desacoplados en función de dominios específicos del negocio, lo que sigue el principio de "separación de responsabilidades". Cada microservicio maneja una parte específica del negocio:

  * gestorLlamadas y gestorCorreos: Manejan la comunicación entrante de diferentes canales, permitiendo la atención a solicitudes y PQRs de clientes de manera eficiente.
  * gestorIncidentes: Centraliza la gestión de incidentes, recibiendo inputs tanto de llamadas como correos y gestionando su ciclo de vida. Esto asegura que las operaciones críticas se mantengan separadas y especializadas.
  * gestorMensajes y gestorAnalistas: Los mensajes automatizados y los analistas que gestionan los incidentes cuentan con servicios separados, lo que permite que cada uno opere y se optimice de manera independiente.
  * gestorFacturación: Se encarga exclusivamente de la facturación, permitiendo que las transacciones financieras estén claramente separadas de la lógica de negocio relacionada con la gestión de clientes y la resolución de incidentes.
  * gestorContrato y gestorClientes: Son responsables de la administración de los contratos y clientes, respectivamente, manteniendo un modelo de datos claramente segmentado.

El desacoplamiento facilita la flexibilidad y la evolución del sistema, permitiendo a ABCall agregar o modificar servicios sin afectar el sistema completo.

* Uso de colas: El servicio ColaSolicitudes actúa como un boker que gestiona las solicitudes entrantes y las distribuye entre los microservicios correspondientes (como gestorIncidentes, gestorAnalistas y gestorFacturación). Las colas proporcionan:
  * Tolerancia a fallos y resiliencia: Si un servicio está temporalmente inactivo o saturado, las solicitudes se encolan y se procesan cuando el servicio esté disponible. Esto evita la pérdida de datos o fallos en la experiencia del usuario.
  * Procesamiento asíncrono: Algunas operaciones, como la creación de incidentes o la facturación, pueden manejarse de manera asíncrona. Las colas permiten que estas operaciones no bloqueen el flujo del sistema, mejorando el rendimiento.
  * Escalabilidad: Las colas permiten que el sistema maneje picos de tráfico, distribuyendo las solicitudes a lo largo del tiempo y evitando la sobrecarga de los microservicios.

* Uso de artefactos independientes para app móvil y portal web: El sistema distingue entre las interfaces de usuario, representadas como artefactos separados: appMóvil y portalWeb. Esta separación asegura que:
  * Independencia de plataforma: Las interacciones desde la app móvil y el portal web están desacopladas, permitiendo diferentes tecnologías o versiones de cliente sin afectar el backend.
  * Experiencia de usuario específica: Cada interfaz está optimizada para el tipo de dispositivo en el que corre, ya sea una aplicación móvil o un sitio web, mejorando la usabilidad y experiencia del cliente.


#Backend


#Frontend Móvil


#Fronted Web
## Vista Despliegue
![Diagrama2](https://github.com/user-attachments/assets/86430706-0f36-4661-8d3f-2038fd6a2a78)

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