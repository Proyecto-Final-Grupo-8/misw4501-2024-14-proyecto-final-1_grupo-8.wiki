> **Nota:** Todo el codigo correspondiente al experimento se encuentra en el repositorio.
## Analisis del experimento
Este experimento tiene como objetivo evaluar la capacidad del sistema de llamadas para manejar grandes volúmenes de tráfico sin comprometer su rendimiento. El sistema se basa en una arquitectura de microservicios, un balanceador de carga y un mecanismo de autoescalado que permite el crecimiento horizontal en función de la demanda.

Además de verificar que el sistema puede mantener su rendimiento durante picos de tráfico, el experimento busca determinar los límites exactos que disparan el autoescalado y generan nuevas instancias. Esto ayudará a identificar cuántas instancias adicionales son necesarias para mantener un rendimiento óptimo en situaciones de alta demanda.

Hipótesis: El sistema es capaz de gestionar hasta 5000 consultas por minuto, manteniendo un tiempo de respuesta inferior a 3 segundos. El balanceador de carga distribuirá eficazmente las solicitudes entre las instancias del servicio de llamadas, mientras que el auto-escalado se activará automáticamente para generar hasta máximo 3 nuevas instancias, al superar el uso de la CPU por instancia del 90%.


### Distribución de Actividades

| Tareas a realizar | Esfuerzo Estimado (Horas) |
-------------------|----------------------------|
| Creacion de microservicios y base de datos | Completado|
| Configurar despliegue en AWs con la imágenes de Docker de los microservicios | Completado |
| Desarrollo de scripts de prueba de carga utilizando JMeter | Completado |
| Pruebas de validacion de informacion y disponibilidad de los servicios | Completado |
| Documentación del experimento y conclusiones | Completado |
| Análisis de resultados y ajustes en la arquitectura según el comportamiento bajo carga | Completado |

### Video Explicación del experimento:
https://uniandes-my.sharepoint.com/:v:/g/personal/d_salamancaz_uniandes_edu_co/EQAQ5OKBKmRFozmsK6yoFBgBuy1YOzfcAA5sFUmSgCFXHg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=wjrggW


### Prueba # 1:
- Simulación de estrés del sistema usando JMeter: 5.000 solicitudes por Minuto
- Estado del sistema: Funcionamiento normal.

![image](https://github.com/user-attachments/assets/d43518f0-e007-42bd-ae22-a7732ab3fda5)
![image](https://github.com/user-attachments/assets/59f71936-af2c-422f-a975-5e394a1d5903)
![image](https://github.com/user-attachments/assets/8dd32e7d-b38f-4887-a893-dc6439f8c9be)
![image](https://github.com/user-attachments/assets/ac7c6f75-a59f-46b2-96ee-ba93e5f6ade4)
![image](https://github.com/user-attachments/assets/ae7c778a-728b-405f-bf64-4bd840824d8e)




### Prueba # 2:
- Simulación de estrés del sistema usando JMeter: 10.000 solicitudes por Minuto
- Estado del sistema: Funcionamiento normal.

![image](https://github.com/user-attachments/assets/b5c49376-2334-4d66-bc08-165327aacb19)
![image](https://github.com/user-attachments/assets/652358d7-b27d-4fe7-8bbc-f5e317df9f36)
![image](https://github.com/user-attachments/assets/6d19c445-c014-439e-8113-3d032c102361)
![image](https://github.com/user-attachments/assets/6c745ad8-9233-456a-99d4-17d0edb6366a)
![image](https://github.com/user-attachments/assets/d1a60d64-836c-4390-b48c-549d42c6fcda)
![image](https://github.com/user-attachments/assets/cd1410fc-b240-4780-b824-300924134576)


### Prueba # 3:
- Simulación de estrés del sistema usando JMeter: 20.000 solicitudes por Minuto
- Estado del sistema: Funcionamiento normal.

![image](https://github.com/user-attachments/assets/88e730d7-30b2-45e8-a947-1c569a99c095)
![image](https://github.com/user-attachments/assets/81cb52a1-fd19-4ebd-904c-a109d7e7f2ee)
![image](https://github.com/user-attachments/assets/b7aa109f-59f6-4e74-83b7-4e7aa9a26b2e)
![image](https://github.com/user-attachments/assets/088105fb-eda3-45b9-a897-572796039631)
![image](https://github.com/user-attachments/assets/b18eed42-c7c4-4227-bde5-12ef49332649)
![image](https://github.com/user-attachments/assets/1f4434e2-28bb-4363-b663-2e61ccd69137)


### Prueba # 3:
- Simulación de estrés del sistema usando JMeter: 40.000 solicitudes por Minuto
- Estado del sistema: Funcionamiento normal.

![image](https://github.com/user-attachments/assets/a059ffce-1f89-41d4-add3-7689eba22062)
![image](https://github.com/user-attachments/assets/7b9da7c3-3545-46a4-9765-af17daaf817d)
![image](https://github.com/user-attachments/assets/d60f4ff2-38a3-43d2-b14c-a4b21dc73bc4)
![image](https://github.com/user-attachments/assets/3aa8c5ee-c7b3-4805-ada5-ffb597254bbf)
![image](https://github.com/user-attachments/assets/e864afe2-4556-42e2-a501-0c549459d304)






