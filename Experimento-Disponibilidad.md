> **Nota:** Todo el codigo correspondiente al experimento se encuentra en el repositorio.
## Analisis del experimento
El experimento de disponibilidad busca garantizar que el sistema de gestión de incidentes mantenga alta disponibilidad y recuperación automática en caso de fallos. El objetivo principal es asegurar que, ante cualquier problema con una instancia del microservicio Gestor de Incidentes, las solicitudes se redirijan automáticamente a otra instancia activa en menos de un minuto. Este experimento se centra en mantener la resiliencia del sistema, distribuyendo las solicitudes entre varias instancias redundantes, y asegurando que los usuarios no experimenten interrupciones en el servicio, ni pérdida de datos.

La arquitectura está diseñada con un API Gateway como punto de entrada central, encargado de recibir y redirigir las solicitudes a los microservicios correspondientes, como el Gestor de Incidentes. Para evitar sobrecargas o pérdida de solicitudes, se emplea una Cola de Incidentes, que permite almacenar temporalmente las solicitudes hasta que puedan ser procesadas por el servicio. Además, se utiliza un Monitor conectado a un Balanceador de Carga. El Monitor realiza chequeos constantes de la salud de los microservicios, y en caso de fallo, notifica al Balanceador de Carga para redirigir automáticamente las solicitudes a otra instancia disponible, asegurando así una recuperación rápida y manteniendo la continuidad del servicio.

Este enfoque depende de la redundancia de las instancias del Gestor de Incidentes, con tres instancias desplegadas en contenedores independientes. En caso de fallo de una instancia, las demás pueden continuar operando, procesando las solicitudes redirigidas por el Balanceador de Carga, sin afectar a los usuarios. La arquitectura también está diseñada para estar desplegada en la nube, lo que permite una escalabilidad flexible y la gestión eficiente de los recursos.

El experimento pretende validar que, en caso de fallo, el sistema pueda detectar el problema y redirigir las solicitudes a otra instancia en menos de un minuto. Esto incluye medir el tiempo de respuesta del Monitor para detectar fallos y la eficiencia del Balanceador de Carga para redistribuir las solicitudes. Se espera que el sistema mantenga una alta disponibilidad, incluso en condiciones de alta carga, cumpliendo con los requisitos de tiempo de recuperación sin pérdida de datos ni interrupciones visibles para los usuarios.


### Distribución de Actividades

| Tareas a realizar | Esfuerzo Estimado (Horas) |
-------------------|----------------------------|
| Creacion de microservicios y base de datos | Completado|
| Configurar despliegue en AWs con la imágenes de Docker de los microservicios | Completado |
| Desarrollo de scripts de prueba de carga utilizando JMeter | Completado |
| Pruebas de validacion de informacion y disponibilidad de los servicios | Completado |
| Documentación del experimento y conclusiones | Completado |
| Análisis de resultados y ajustes en la arquitectura según el comportamiento bajo carga | Completado |

### Video Explicacion del experimento:
https://uniandes-my.sharepoint.com/:v:/g/personal/d_salamancaz_uniandes_edu_co/ES59ctVu6UxLjjndELgMWigBJfljeW7qs_hujz_9x6_WdQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=dmsOej

### Prueba # 1 experimento:
- Simulación de estrés del sistema usando JMeter: 100.000 solicitudes.
- Estado del sistema: Funcionamiento normal, las 3 Instancias funcionando correctamente.

![image](https://github.com/user-attachments/assets/6b2ca5df-03f4-4279-8ddb-bad9e9840416)
![image](https://github.com/user-attachments/assets/9c974957-2cdb-477e-8a69-b6df54463ec1)
![image](https://github.com/user-attachments/assets/98a46922-23cb-410e-9047-1463e6b01775)
![image](https://github.com/user-attachments/assets/a03cb511-b30a-4243-89f0-89fbf2338b28)

### Prueba # 2 experimento:
- Simulación de estrés del sistema usando JMeter: 100.000 solicitudes.
- Estado del sistema: Funcionamiento fallando, 1 instancia falla, 2 Instancias funcionando correctamente.

<img width="958" alt="image" src="https://github.com/user-attachments/assets/f78c498e-ab6e-47c6-a486-0d75d29d3450">
<img width="835" alt="image" src="https://github.com/user-attachments/assets/d1a35abd-6c6d-49a4-bff5-aa7d1a362314">
<img width="779" alt="image" src="https://github.com/user-attachments/assets/89c8ce9d-9d94-4659-bbb1-9ac63565bbfa">
<img width="767" alt="image" src="https://github.com/user-attachments/assets/e6a103ce-8bde-475e-ba54-9c627d06a2a7">
<img width="922" alt="image" src="https://github.com/user-attachments/assets/80f390b8-d50e-4660-8a5d-02e4cf1d60f1">


