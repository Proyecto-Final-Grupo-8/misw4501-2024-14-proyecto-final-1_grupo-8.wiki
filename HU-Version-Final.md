|Identificador|HU024|
|----------------|---------------------------------------|
|Nombre|Inicio de sesión en el sistema (Login)|
|Descripción|Como usuario registrado de ABCall, quiero iniciar sesión en el sistema utilizando mis credenciales, para poder acceder a mis incidentes y configuraciones personales de manera segura.|
|Criterios de aceptación|<ol><li>El formulario de inicio de sesión debe tener campos para ingresar el correo electrónico y la contraseña.</li><li>El sistema debe validar las credenciales y, si son correctas, permitir el acceso al usuario.</li><li>Si las credenciales son incorrectas, el sistema debe mostrar un mensaje de error.</li><li>Debe existir la opción de recuperar la contraseña en caso de que el usuario la haya olvidado.</li></ol>|
|Autor|Diego Alejandro Correa Díaz|

### **Revisión**
|Criterio|Comentario|Realizado por|
|---------------|--------|--------|
|`Completa`|La historia está completa e incluye los aspectos necesarios para la autenticación segura.|Daniela Báez Rincón|
|`Consistente`|La historia es consistente y aborda las acciones clave para el inicio de sesión.|Daniela Báez Rincón|
|`Negociable`|La historia es negociable, con posibilidad de ajustar ciertos detalles de la validación de credenciales.|Daniela Báez Rincón|
|`Valiosa`|Es valiosa porque permite que los usuarios accedan de manera segura al sistema.|Daniela Báez Rincón|
|`Estimable`|Es estimable porque los componentes y tareas a desarrollar están bien definidos.|Daniela Báez Rincón|
|`Pequeña`|La historia es pequeña, abordable dentro de un sprint.|Daniela Báez Rincón|
|`Comprobable`|Los criterios de aceptación son claros y verificables mediante pruebas.|Daniela Báez Rincón|

---

|Identificador|HU025|
|----------------|---------------------------------------|
|Nombre|Registro de nuevo usuario en el sistema|
|Descripción|Como nuevo usuario de ABCall, quiero registrarme en el sistema proporcionando mis datos, para poder acceder a la plataforma y comenzar a gestionar incidentes.|
|Criterios de aceptación|<ol><li>El formulario de registro debe incluir campos para nombre completo, correo electrónico, contraseña, y confirmación de contraseña.</li><li>El sistema debe validar que los campos sean correctos y que el correo no esté ya registrado.</li><li>La contraseña debe cumplir con los requisitos de seguridad (mínimo de 8 caracteres, incluir al menos una mayúscula, un número y un símbolo).</li><li>Una vez registrado, el sistema debe enviar un correo de confirmación al usuario con un enlace para activar la cuenta.</li><li>El registro debe completarse solo cuando el usuario haya activado la cuenta mediante el enlace de verificación.</li></ol>|
|Autor|Diego Alejandro Correa Díaz|

### **Revisión**
|Criterio|Comentario|Realizado por|
|---------------|--------|--------|
|`Completa`|La historia está completa y cubre los pasos necesarios para el registro de un nuevo usuario.|David Salamanca Zambrano|
|`Consistente`|La historia es consistente y sigue un flujo lógico para el registro seguro de usuarios.|David Salamanca Zambrano|
|`Negociable`|Es negociable, ya que ciertos campos o pasos pueden ajustarse según las necesidades del proyecto.|David Salamanca Zambrano|
|`Valiosa`|Es valiosa porque permite que nuevos usuarios accedan a la plataforma.|David Salamanca Zambrano|
|`Estimable`|Es estimable, ya que el desarrollo está bien definido y los pasos son claros.|David Salamanca Zambrano|
|`Pequeña`|El tamaño de la historia es adecuado para ser implementado en un sprint.|David Salamanca Zambrano|
|`Comprobable`|Los criterios de aceptación son verificables a través de pruebas funcionales.|David Salamanca Zambrano|

Aquí tienes la historia de usuario para el **ingreso de issues** en el formato solicitado:

---

|Identificador|HU026|
|----------------|---------------------------------------|
|Nombre|Ingreso de Incidentes (Issues)|
|Descripción|Como usuario de ABCall, quiero ingresar un nuevo incidente en el sistema a través de un formulario, para que el equipo de soporte pueda gestionarlo y solucionarlo lo antes posible.|
|Criterios de aceptación|<ol><li>El formulario de ingreso debe incluir campos obligatorios como descripción del incidente, categoría, y nivel de urgencia.</li><li>El sistema debe validar que todos los campos estén llenos y que no contengan caracteres no permitidos.</li><li>Una vez enviado el incidente, el usuario debe recibir un número de incidente y un correo de confirmación con los detalles del mismo.</li><li>El sistema debe asignar automáticamente el incidente a un gestor disponible y mostrar el estado de asignación al usuario.</li><li>Debe haber un campo opcional para adjuntar documentos o capturas de pantalla relevantes.</li></ol>|
|Autor|Diego Alejandro Correa Díaz|

### **Revisión**
|Criterio|Comentario|Realizado por|
|---------------|--------|--------|
|`Completa`|La historia incluye todos los campos necesarios para ingresar un incidente en el sistema.|Julio Cárdenas Sotelo|
|`Consistente`|La historia es consistente y sigue el proceso esperado para registrar un incidente.|Julio Cárdenas Sotelo|
|`Negociable`|Es negociable, ya que ciertos campos o validaciones pueden ser ajustados según la necesidad del cliente.|Julio Cárdenas Sotelo|
|`Valiosa`|Es valiosa porque permite a los usuarios reportar problemas para su pronta resolución.|Julio Cárdenas Sotelo|
|`Estimable`|Es estimable, ya que los criterios están bien definidos y pueden ser fácilmente medidos.|Julio Cárdenas Sotelo|
|`Pequeña`|La historia es lo suficientemente pequeña como para ser implementada en un sprint.|Julio Cárdenas Sotelo|
|`Comprobable`|Los criterios de aceptación son verificables y se pueden probar mediante casos de prueba específicos.|Julio Cárdenas Sotelo|

Aquí tienes la historia de usuario para el **registro de clientes con la elección de un plan** en el formato solicitado:

---

|Identificador|HU027|
|----------------|---------------------------------------|
|Nombre|Registro de Cliente y Selección de Plan|
|Descripción|Como cliente de ABCall, quiero registrarme en el sistema y seleccionar un plan de servicio adecuado para mi empresa, para poder utilizar las funcionalidades de la plataforma según mis necesidades.|
|Criterios de aceptación|<ol><li>El formulario de registro debe incluir campos para nombre de la empresa, correo electrónico de contacto, y teléfono.</li><li>Debe haber una sección donde el cliente pueda seleccionar uno de los planes disponibles.</li><li>El sistema debe mostrar una descripción clara de las características y precios de cada plan antes de la selección.</li><li>Una vez seleccionado el plan, el cliente debe recibir un correo de confirmación con los detalles de su registro y plan seleccionado.</li><li>El sistema debe validar que los campos obligatorios estén completos y que el correo electrónico no esté ya registrado.</li><li>El cliente debe tener la opción de cambiar el plan dentro de los primeros 30 días desde el registro.</li></ol>|
|Autor|Diego Alejandro Correa Díaz|

### **Revisión**
|Criterio|Comentario|Realizado por|
|---------------|--------|--------|
|`Completa`|La historia está completa y cubre los pasos necesarios para el registro del cliente y la selección de un plan.|Daniela Báez Rincón|
|`Consistente`|La historia es consistente y detalla el flujo adecuado de registro y elección de plan.|Daniela Báez Rincón|
|`Negociable`|Es negociable, ya que se pueden ajustar los detalles de los planes o las validaciones según sea necesario.|Daniela Báez Rincón|
|`Valiosa`|Es valiosa porque permite que los clientes seleccionen el plan más adecuado a sus necesidades y usen la plataforma.|Daniela Báez Rincón|
|`Estimable`|Es estimable, ya que los criterios y funcionalidades son claros y medibles.|Daniela Báez Rincón|
|`Pequeña`|La historia tiene un tamaño adecuado y puede ser completada dentro de un sprint.|Daniela Báez Rincón|
|`Comprobable`|Los criterios de aceptación son comprobables mediante casos de prueba específicos para la validación del registro y selección de plan.|Daniela Báez Rincón|

---

Aquí tienes la historia de usuario para la **búsqueda de usuarios** cuando el rol es de **operario**:

---

|Identificador|HU028|
|----------------|---------------------------------------|
|Nombre|Búsqueda de Usuarios (Operario)|
|Descripción|Como operario de ABCall, quiero buscar usuarios en el sistema utilizando diferentes filtros, para poder visualizar rápidamente la información del usuario y gestionar sus solicitudes o incidentes.|
|Criterios de aceptación|<ol><li>El sistema debe permitir al operario realizar búsquedas por nombre de usuario, correo electrónico, o número de incidente.</li><li>El sistema debe mostrar una lista con los resultados de la búsqueda incluyendo el nombre del usuario, correo electrónico, y estado de los incidentes.</li><li>El operario debe poder filtrar los resultados de la búsqueda por estado de los incidentes (abierto, en progreso, resuelto).</li><li>Si no se encuentran resultados, el sistema debe mostrar un mensaje indicando que no se han encontrado usuarios con los criterios de búsqueda especificados.</li><li>El sistema debe permitir que el operario acceda a los detalles de un usuario o incidente desde los resultados de la búsqueda.</li></ol>|
|Autor|Diego Alejandro Correa Díaz|

### **Revisión**
|Criterio|Comentario|Realizado por|
|---------------|--------|--------|
|`Completa`|La historia cubre las funcionalidades necesarias para que un operario realice búsquedas eficientes de usuarios.|David Salamanca Zambrano|
|`Consistente`|La historia es consistente con el rol de operario y sus responsabilidades en la plataforma.|David Salamanca Zambrano|
|`Negociable`|Es negociable, ya que podrían añadirse más filtros o cambiarse algunos criterios según las necesidades del proyecto.|David Salamanca Zambrano|
|`Valiosa`|Es valiosa porque permite que el operario gestione de manera efectiva las solicitudes y incidentes de los usuarios.|David Salamanca Zambrano|
|`Estimable`|Es estimable porque los componentes y criterios de la historia están bien definidos.|David Salamanca Zambrano|
|`Pequeña`|La historia es pequeña y puede implementarse dentro de un sprint.|David Salamanca Zambrano|
|`Comprobable`|Los criterios de aceptación son medibles y se pueden verificar mediante casos de prueba específicos.|David Salamanca Zambrano|


---

|Identificador|HU029|
|----------------|---------------------------------------|
|Nombre|Visualización de Información del Cliente (Operario)|
|Descripción|Como operario de ABCall, quiero ver la información detallada de un cliente, para poder gestionar sus incidentes o solicitudes de manera más eficiente.|
|Criterios de aceptación|<ol><li>El sistema debe permitir al operario acceder a la información de un cliente desde los resultados de búsqueda o desde una lista de clientes.</li><li>La información del cliente debe incluir nombre de la empresa, contacto principal, correo electrónico, teléfono, y el plan de servicio activo.</li><li>El sistema debe mostrar una lista de incidentes o solicitudes abiertas asociadas a ese cliente, con su estado actual.</li><li>El operario debe poder ver los detalles de cada incidente o solicitud del cliente.</li></ol>|
|Autor|Diego Alejandro Correa Díaz|

### **Revisión**
|Criterio|Comentario|Realizado por|
|---------------|--------|--------|
|`Completa`|La historia está completa y cubre las necesidades del operario para visualizar la información de un cliente.|Daniela Báez Rincón|
|`Consistente`|La historia es consistente, permitiendo que el operario acceda y gestione la información del cliente de forma adecuada.|Daniela Báez Rincón|
|`Negociable`|Es negociable, ya que podrían añadirse otros campos de información o funcionalidades adicionales según las necesidades.|Daniela Báez Rincón|
|`Valiosa`|Es valiosa porque facilita la gestión de los clientes y sus incidentes de forma centralizada.|Daniela Báez Rincón|
|`Estimable`|Es estimable ya que los criterios son claros y los elementos a desarrollar están bien definidos.|Daniela Báez Rincón|
|`Pequeña`|La historia tiene un tamaño adecuado para implementarse dentro de un sprint.|Daniela Báez Rincón|
|`Comprobable`|Los criterios de aceptación son verificables mediante pruebas, asegurando que la funcionalidad cumpla con los requisitos.|Daniela Báez Rincón|

---

|Identificador|HU030|
|----------------|---------------------------------------|
|Nombre|Visualización de Issue y Sub-Issues (Operario)|
|Descripción|Como operario de ABCall, quiero ver la información detallada de un issue y sus sub-issues, para poder gestionar y monitorear el progreso de los incidentes de manera más eficiente.|
|Criterios de aceptación|<ol><li>El sistema debe permitir al operario acceder a la información de un issue desde la lista de incidentes o resultados de búsqueda.</li><li>La página de detalle del issue debe mostrar la descripción del incidente principal, estado actual, prioridad, y gestor asignado.</li><li>Debe haber una sección donde se muestren los sub-issues asociados, incluyendo estado, prioridad, y gestor asignado a cada sub-issue.</li><li>El operario debe poder expandir cada sub-issue para ver sus detalles, incluyendo las acciones realizadas y los comentarios de otros gestores.</li><li>El sistema debe permitir al operario añadir notas internas o comentarios tanto en el issue principal como en los sub-issues.</li><li>El sistema debe actualizar el estado del issue principal basado en el progreso de los sub-issues.</li></ol>|
|Autor|Diego Alejandro Correa Díaz|

### **Revisión**
|Criterio|Comentario|Realizado por|
|---------------|--------|--------|
|`Completa`|La historia está completa y cubre los elementos necesarios para visualizar y gestionar un issue y sus sub-issues.|David Salamanca Zambrano|
|`Consistente`|La historia es consistente con la gestión de incidentes complejos, facilitando la visualización jerárquica del issue y sub-issues.|David Salamanca Zambrano|
|`Negociable`|Es negociable, ya que pueden añadirse o ajustarse más detalles de los sub-issues o acciones del operario.|David Salamanca Zambrano|
|`Valiosa`|Es valiosa porque permite gestionar incidentes complejos de manera clara y organizada.|David Salamanca Zambrano|
|`Estimable`|Es estimable, ya que los criterios de aceptación son claros y las tareas a implementar están bien definidas.|David Salamanca Zambrano|
|`Pequeña`|La historia tiene un tamaño adecuado y es abordable dentro de un sprint.|David Salamanca Zambrano|
|`Comprobable`|Los criterios de aceptación son medibles y verificables mediante pruebas funcionales del sistema.|David Salamanca Zambrano|

---

|Identificador|HU031|
|----------------|---------------------------------------|
|Nombre|Visualización de Métricas del Operario|
|Descripción|Como operario de ABCall, quiero visualizar mis métricas de rendimiento, para poder monitorear mi desempeño en la gestión de incidentes y mejorar mis tiempos de resolución.|
|Criterios de aceptación|<ol><li>El sistema debe permitir al operario acceder a una sección de métricas desde su perfil o menú principal.</li><li>Las métricas deben incluir el número de incidentes gestionados, tiempo promedio de resolución, y porcentaje de incidentes resueltos dentro del tiempo límite.</li><li>Debe haber gráficos visuales como barras o líneas que muestren el progreso del operario a lo largo del tiempo (diario, semanal, mensual).</li><li>El operario debe poder filtrar las métricas por categorías de incidentes y períodos de tiempo (día, semana, mes).</li><li>El sistema debe mostrar comparaciones del rendimiento del operario con el promedio de los demás operarios.</li><li>El operario debe recibir recomendaciones basadas en su rendimiento para mejorar su desempeño.</li></ol>|
|Autor|Diego Alejandro Correa Díaz|

### **Revisión**
|Criterio|Comentario|Realizado por|
|---------------|--------|--------|
|`Completa`|La historia está completa y cubre las funcionalidades necesarias para que el operario visualice sus métricas de rendimiento.|Julio Cárdenas Sotelo|
|`Consistente`|La historia es consistente con las necesidades de monitoreo de rendimiento del operario.|Julio Cárdenas Sotelo|
|`Negociable`|Es negociable, ya que pueden ajustarse los tipos de métricas o filtros según las necesidades del operario.|Julio Cárdenas Sotelo|
|`Valiosa`|Es valiosa porque proporciona al operario una visión clara de su rendimiento y áreas de mejora.|Julio Cárdenas Sotelo|
|`Estimable`|Es estimable, ya que las funcionalidades están bien definidas y pueden ser implementadas dentro de un sprint.|Julio Cárdenas Sotelo|
|`Pequeña`|La historia tiene un tamaño adecuado, abordable en un sprint.|Julio Cárdenas Sotelo|
|`Comprobable`|Los criterios de aceptación son medibles mediante la visualización de las métricas generadas por el sistema.|Julio Cárdenas Sotelo|

