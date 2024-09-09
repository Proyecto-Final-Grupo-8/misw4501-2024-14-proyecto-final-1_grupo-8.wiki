| **Código** | **Descripción** |
|--------|-------------|
| HA001  | Como Usuario, cuando introduzco mis credenciales correctamente, dado que la operación es normal, quiero que el sistema valide las credenciales y asigne los roles correspondientes para asegurarme de que el acceso sea autenticado correctamente. Esto debe suceder con el 100% de accesos autenticados. |

| **Elemento** | **Análisis** |
|----------|----------|
| `Atributo Calidad`  | Seguridad - Autorización |
|  `Escenario` | Autenticación Segura |
|  `Fuente` | Usuario |
|  `Estímulo` | Un usuario introduce sus credenciales correctamente |
|  `Artefacto` | Servicio de autenticación y control de acceso |
|  `Respuesta` | Validar credenciales y asignar roles |
|  `Medida de la Respuesta` | 100% de accesos autenticados |
|  `Ambiente` | Operación normal |

---

| **Código** | **Descripción** |
|--------|-------------|
| HA002  | Como una empresa cliente, cuando se presenta un aumento masivo de consultas y transacciones en eventos especiales, dado que la operación es normal pero de alta demanda, quiero que el sistema maneje hasta 5000 consultas por minuto al servicio de llamadas sin afectar el rendimiento para mantener la continuidad del servicio. Esto debe suceder con un tiempo de respuesta por debajo de 3 segundos. |

| **Elemento** | **Análisis** |
|----------|----------|
| `Atributo Calidad`  | Escalabilidad |
|  `Escenario` | Aumento de transacciones en eventos especiales |
|  `Fuente` | Varias empresas clientes |
|  `Estímulo` | Aumento masivo de consultas y transacciones |
|  `Artefacto` | API Gateway |
|  `Respuesta` | El sistema debe manejar hasta 5000 consultas por minuto sin afectar el rendimiento |
|  `Medida de la Respuesta` | Mantener el tiempo de respuesta por debajo de 3 segundos |
|  `Ambiente` | Operación normal de Alta demanda |

---

| **Código** | **Descripción** |
|--------|-------------|
| HA003  | Como Arquitecto del sistema de facturación, cuando se genera una facturación a fin de mes, dado que la operación es normal, quiero que el sistema genere la facturación sin pérdida de datos para garantizar la consistencia al 100% y sin corrupción de la información. Esto debe suceder con consistencia total sin pérdida de información. |

| **Elemento** | **Análisis** |
|----------|----------|
| `Atributo Calidad`  | Integridad |
|  `Escenario` | Generación de facturas |
|  `Fuente` | Sistema de facturación |
|  `Estímulo` | Generación de facturas a fin de mes |
|  `Artefacto` | gestorfacturacion y base de datos |
|  `Respuesta` | La facturación se genera sin pérdida de datos |
|  `Medida de la Respuesta` | Garantizar la consistencia al 100%, sin pérdida o corrupción de información |
|  `Ambiente` | Operación Normal |

---

| **Código** | **Descripción** |
|--------|-------------|
| HA004  | Como usuario de la app móvil, cuando realizo una consulta sobre el estado de un incidente, dado que la operación es normal, quiero que el sistema retorne el estado del incidente de forma exitosa para obtener la información actualizada de manera rápida. Esto debe suceder con un tiempo de respuesta inferior a 1.5 segundos. |

| **Elemento** | **Análisis** |
|----------|----------|
| `Atributo Calidad`  | Latencia |
|  `Escenario` | Consulta del estado de un incidente |
|  `Fuente` | Usuario de la app móvil |
|  `Estímulo` | Realiza una consulta sobre el estado de un incidente |
|  `Artefacto` | motorbusqueda |
|  `Respuesta` | El sistema retorna el estado del incidente de forma exitosa |
|  `Medida de la Respuesta` | La respuesta debe ser entregada en menos de 1.5 segundos |
|  `Ambiente` | Operación normal |

---

| **Código** | **Descripción** |
|--------|-------------|
| HA005  | Como Arquitecto del servicio API Gateway, cuando el API no registra la confirmación del Gestor de Incidentes, dado que ocurre un fallo en el microservicio, quiero que el sistema redirija automáticamente las solicitudes a otra instancia para mantener la disponibilidad del servicio. Esto debe suceder con un tiempo de recuperación menor o igual a 1 minuto. |

| **Elemento** | **Análisis** |
|----------|----------|
| `Atributo Calidad`  | Disponibilidad |
|  `Escenario` | El API Getway no registra mensaje confirmación del gestorIncidentes |
|  `Fuente` | Servicio API Getway |
|  `Estímulo` | El micro servicio de API envía una solicitud al gestorIncidentes |
|  `Artefacto` | GestorIncidentes |
|  `Respuesta` | Redirigir automáticamente las solicitudes a otra instancia |
|  `Medida de la Respuesta` | Tiempo de recuperación ≤ 1 minuto |
|  `Ambiente` | Fallo de microservicio |

---

| **Código** | **Descripción** |
|--------|-------------|
| HA006  | Como arquitecto del sistema, cuando solicito la sincronización de datos entre sistemas externos, dado que la integración ocurre en tiempo real, quiero que los datos se sincronicen sin errores para asegurar una integración exitosa. Esto debe suceder con una tasa de éxito del 95% en las sincronizaciones. |

| **Elemento** | **Análisis** |
|----------|----------|
| `Atributo Calidad`  | Facilidad de integración |
|  `Escenario` | Sincronización con sistema externo |
|  `Fuente` | Sistema externo |
|  `Estímulo` | Solicita sincronización de datos entre sistemas |
|  `Artefacto` | API Gateway y gestorClientes |
|  `Respuesta` | Los datos se sincronizan sin errores |
|  `Medida de la Respuesta` | La sincronización debe completarse exitosamente en un 95% de los casos |
|  `Ambiente` | Integración en tiempo real |
