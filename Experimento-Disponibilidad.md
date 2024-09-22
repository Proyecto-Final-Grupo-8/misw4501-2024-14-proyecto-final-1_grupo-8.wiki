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

### Prueba # 1:
- Simulación de estrés del sistema usando JMeter: 100.000 solicitudes.
- Estado del sistema: Funcionamiento normal, las 3 Instancias funcionando correctamente.

![image](https://github.com/user-attachments/assets/6b2ca5df-03f4-4279-8ddb-bad9e9840416)
![image](https://github.com/user-attachments/assets/9c974957-2cdb-477e-8a69-b6df54463ec1)
![image](https://github.com/user-attachments/assets/98a46922-23cb-410e-9047-1463e6b01775)
![image](https://github.com/user-attachments/assets/a03cb511-b30a-4243-89f0-89fbf2338b28)

Resultados:
* Tiempo promedio de respuesta estable (~134 ms).
* Desviación estándar controlada, con una variabilidad aceptable en los tiempos de respuesta (GET: 128.47 ms, POST: 98.50 ms).
* Throughput alto (668.5 solicitudes/segundo), con 0% de errores.
* Conclusión: El sistema muestra un desempeño óptimo con todas las instancias activas, procesando la carga con latencias bajas y sin errores. Esto valida la eficiencia de la arquitectura cuando está completamente operativa.


### Prueba # 2:
- Simulación de estrés del sistema usando JMeter: 100.000 solicitudes.
- Estado del sistema: Funcionamiento fallando, 1 instancia falla, 2 Instancias funcionando correctamente.

![image](https://github.com/user-attachments/assets/f78c498e-ab6e-47c6-a486-0d75d29d3450)
![image](https://github.com/user-attachments/assets/89c8ce9d-9d94-4659-bbb1-9ac63565bbfa)
![image](https://github.com/user-attachments/assets/e6a103ce-8bde-475e-ba54-9c627d06a2a7)
![image](https://github.com/user-attachments/assets/d1a35abd-6c6d-49a4-bff5-aa7d1a362314)
![image](https://github.com/user-attachments/assets/69394bff-ce46-4732-a50e-bbf14246f462)

Resultados:
* Tiempo promedio de respuesta aumenta (~203 ms), con una mayor variabilidad (GET: 149.25 ms, POST: 134.29 ms).
* Throughput disminuye (~450.2 solicitudes/segundo).
* No se reportan errores, lo que indica que el sistema sigue respondiendo bien a la carga.
* Conclusión: El sistema maneja el fallo de una instancia con una leve degradación del rendimiento, pero sigue operando dentro de márgenes aceptables. El balanceador de carga redistribuye efectivamente las solicitudes entre las instancias restantes.

### Prueba # 3:
- Simulación de estrés del sistema usando JMeter: 100.000 solicitudes.
- Estado del sistema: Funcionamiento fallando, 2 instancias fallan, 1 Instancia funcionando correctamente.

![image](https://github.com/user-attachments/assets/6b2ca5df-03f4-4279-8ddb-bad9e9840416)
![image](https://github.com/user-attachments/assets/d4fe9f81-82ae-4cda-a96c-76cee969006e)
![image](https://github.com/user-attachments/assets/50a8efe8-732d-4298-964d-c6268c144cd0)
![image](https://github.com/user-attachments/assets/20ef8fdb-da37-45f3-8053-e6b186e1ba54)
![image](https://github.com/user-attachments/assets/faf04027-388e-4b68-afe9-8d921a0fcf5d)

Resultados:
* El tiempo de respuesta se incrementa notablemente (GET: 247 ms, POST: 254 ms).
* Mayor variabilidad en tiempos de respuesta (GET: 203.04 ms, POST: 170.67 ms).
* Throughput significativamente más bajo (~372.7 solicitudes/segundo).
* La instancia restante muestra signos de sobrecarga, pero el sistema aún procesa las solicitudes sin errores.
* Conclusión: Aunque el sistema puede funcionar con una sola instancia, la capacidad de procesamiento se reduce drásticamente, lo que resulta en tiempos de respuesta más altos y un throughput bajo. La arquitectura es resiliente, pero la pérdida de dos instancias afecta visiblemente el rendimiento.

## Conclusion del experimento:

Las pruebas confirman que el sistema puede redirigir automáticamente las solicitudes a las instancias activas restantes en caso de fallos parciales, manteniendo la alta disponibilidad. En todas las pruebas, el sistema no registró errores en el procesamiento de las solicitudes, lo que valida que las solicitudes se procesan sin pérdida de datos, incluso cuando una o dos instancias fallan.

El sistema demuestra que puede cumplir con el tiempo de recuperación de menos de un minuto cuando una o dos instancias fallan, ya que el balanceador de carga y el monitor redirigen eficientemente las solicitudes. No obstante, los tiempos de respuesta se incrementan a medida que se reduce el número de instancias disponibles, lo que afecta la experiencia del usuario en situaciones de fallo parcial.

A medida que las instancias fallan, el rendimiento global del sistema (throughput y latencia) se ve afectado de forma proporcional. En la prueba 3, con una sola instancia activa, el throughput se reduce significativamente y los tiempos de respuesta aumentan casi al doble. Esto refuerza la importancia de contar con redundancia en las instancias para garantizar un rendimiento aceptable.

El sistema es resiliente frente a la pérdida de una o dos instancias. El balanceo de carga cumple su función de redirigir las solicitudes de forma eficiente y sin intervención manual, lo que asegura la continuidad del servicio.

En las pruebas 2 y 3, el incremento en los tiempos de respuesta se debe principalmente a la reducción de la capacidad de procesamiento disponible. Sin embargo, el sistema sigue procesando todas las solicitudes correctamente.

El experimento confirma que el sistema es capaz de cumplir con la hipótesis de alta disponibilidad en situaciones de fallo parcial, validando que las solicitudes son redirigidas correctamente y procesadas sin pérdida de datos. El balanceo de carga, la redundancia de instancias y la capacidad de recuperación automática del sistema son efectivas en casos de fallos de una o dos instancias. 