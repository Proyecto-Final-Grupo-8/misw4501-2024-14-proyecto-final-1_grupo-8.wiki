| **Identificador** | **HU01** |
|----------------|---------------------------------------|
| **Nombre** | Inicio de sesión en el sistema (Login) |
| **Descripción** | Como usuario registrado de ABCall, quiero iniciar sesión en el sistema utilizando mis credenciales, para poder acceder a mis incidentes y configuraciones personales de manera segura. |
| **Criterios de aceptación** | <ol><li>El formulario de inicio de sesión debe tener campos para ingresar el correo electrónico y la contraseña.</li><li>El sistema debe validar las credenciales y, si son correctas, permitir el acceso al usuario.</li><li>Si las credenciales son incorrectas, el sistema debe mostrar un mensaje de error.</li><li>Debe existir la opción de recuperar la contraseña en caso de que el usuario la haya olvidado.</li></ol> |
| **Autor** | Diego Alejandro Correa Díaz |
| **Mockups** | [Mockups](https://www.figma.com/community/file/1417205531080891660/proyecto-final-mockups-v1-1) |

### **Revisión**

| **Criterio** | **Comentario** | **Realizado por** |
|---------------|--------|--------|
| `Completa` | La historia está completa e incluye los aspectos necesarios para la autenticación segura. | Daniela Báez Rincón |
| `Consistente` | La historia es consistente y aborda las acciones clave para el inicio de sesión. | Daniela Báez Rincón |
| `Negociable` | La historia es negociable, con posibilidad de ajustar ciertos detalles de la validación de credenciales. | Daniela Báez Rincón |
| `Valiosa` | Es valiosa porque permite que los usuarios accedan de manera segura al sistema. | Daniela Báez Rincón |
| `Estimable` | Es estimable porque los componentes y tareas a desarrollar están bien definidos. | Daniela Báez Rincón |
| `Pequeña` | La historia es pequeña, abordable dentro de un sprint. | Daniela Báez Rincón |
| `Comprobable` | Los criterios de aceptación son claros y verificables mediante pruebas. | Daniela Báez Rincón |

---

| **Identificador** | **HU02** |
|----------------|---------------------------------------|
| **Nombre** | Registro de nuevo usuario en el sistema |
| **Descripción** | Como nuevo usuario de ABCall, quiero registrarme en el sistema proporcionando mis datos, para poder acceder a la plataforma y comenzar a gestionar incidentes. |
| **Criterios de aceptación** | <ol><li>El formulario de registro debe incluir campos para nombre completo, correo electrónico, contraseña, y confirmación de contraseña.</li><li>El sistema debe validar que los campos sean correctos y que el correo no esté ya registrado.</li><li>La contraseña debe cumplir con los requisitos de seguridad (mínimo de 8 caracteres, incluir al menos una mayúscula, un número y un símbolo).</li><li>Una vez registrado, el sistema debe enviar un correo de confirmación al usuario con un enlace para activar la cuenta.</li><li>El registro debe completarse solo cuando el usuario haya activado la cuenta mediante el enlace de verificación.</li></ol> |
| **Autor** | Diego Alejandro Correa Díaz |
| **Mockups** | [Mockups](https://www.figma.com/community/file/1417205531080891660/proyecto-final-mockups-v1-1) |

### **Revisión**

| **Criterio** | **Comentario** | **Realizado por** |
|---------------|--------|--------|
| `Completa` | La historia está completa y cubre los pasos necesarios para el registro de un nuevo usuario. | David Salamanca Zambrano |
| `Consistente` | La historia es consistente y sigue un flujo lógico para el registro seguro de usuarios. | David Salamanca Zambrano |
| `Negociable` | Es negociable, ya que ciertos campos o pasos pueden ajustarse según las necesidades del proyecto. | David Salamanca Zambrano |
| `Valiosa` | Es valiosa porque permite que nuevos usuarios accedan a la plataforma. | David Salamanca Zambrano |
| `Estimable` | Es estimable, ya que el desarrollo está bien definido y los pasos son claros. | David Salamanca Zambrano |
| `Pequeña` | El tamaño de la historia es adecuado para ser implementado en un sprint. | David Salamanca Zambrano |
| `Comprobable` | Los criterios de aceptación son verificables a través de pruebas funcionales. | David Salamanca Zambrano |

---

| **Identificador** | **HU03** |
|----------------|---------------------------------------|
| **Nombre** | Ingreso de Incidentes (Issues) |
| **Descripción** | Como usuario de ABCall, quiero ingresar un nuevo incidente en el sistema a través de un formulario, para que el equipo de soporte pueda gestionarlo y solucionarlo lo antes posible. |
| **Criterios de aceptación** | <ol><li>El formulario de ingreso debe incluir campos obligatorios como descripción del incidente, categoría, y nivel de urgencia.</li><li>El sistema debe validar que todos los campos estén llenos y que no contengan caracteres no permitidos.</li><li>Una vez enviado el incidente, el usuario debe recibir un número de incidente y un correo de confirmación con los detalles del mismo.</li><li>El sistema debe asignar automáticamente el incidente a un gestor disponible y mostrar el estado de asignación al usuario.</li><li>Debe haber un campo opcional para adjuntar documentos o capturas de pantalla relevantes.</li></ol> |
| **Autor** | Diego Alejandro Correa Díaz |
| **Mockups** | [Mockups](https://www.figma.com/community/file/1417205531080891660/proyecto-final-mockups-v1-1) |

### **Revisión**

| **Criterio** | **Comentario** | **Realizado por** |
|---------------|--------|--------|
| `Completa` | La historia incluye todos los campos necesarios para ingresar un incidente en el sistema. | Julio Cárdenas Sotelo |
| `Consistente` | La historia es consistente y sigue el proceso esperado para registrar un incidente. | Julio Cárdenas Sotelo |
| `Negociable` | Es negociable, ya que ciertos campos o validaciones pueden ser ajustados según la necesidad del cliente. | Julio Cárdenas Sotelo |
| `Valiosa` | Es valiosa porque permite a los usuarios reportar problemas para su pronta resolución. | Julio Cárdenas Sotelo |
| `Estimable` | Es estimable, ya que los criterios están bien definidos y pueden ser fácilmente medidos. | Julio Cárdenas Sotelo |
| `Pequeña` | La historia es lo suficientemente pequeña como para ser implementada en un sprint. | Julio Cárdenas Sotelo |
| `Comprobable` | Los criterios de aceptación son verificables y se pueden probar mediante casos de prueba específicos. | Julio Cárdenas Sotelo |