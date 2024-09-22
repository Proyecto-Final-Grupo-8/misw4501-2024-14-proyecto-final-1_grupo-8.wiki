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
- Simulación de estrés del sistema usando JMeter: 100.000 solicitudes.
- Estado del sistema: Funcionamiento normal.

![image](https://github.com/user-attachments/assets/e0d7cc9f-af4f-4d67-9a33-90629b44a280)
![image](https://github.com/user-attachments/assets/3fdbebab-39f8-45ae-8c69-94cc0284caa8)
![image](https://github.com/user-attachments/assets/0d15c9cb-86c8-4199-8e8c-ba1f862e2782)
![image](https://github.com/user-attachments/assets/7f494671-a86d-456e-8ad5-659e973b82b2)
![image](https://github.com/user-attachments/assets/88b5b99a-4dcc-4b5a-a097-36fe62f43e6d)
![image](https://github.com/user-attachments/assets/410e520c-f6b8-4a45-8a41-bf6f7a160dea)


### Prueba # 2:
- Simulación de estrés del sistema usando JMeter: 200.000 solicitudes.
- Estado del sistema: Funcionamiento normal.

![image](https://github.com/user-attachments/assets/c05bb80a-aaa6-476f-aee0-e1f88454f5d9)
<img width="771" alt="image" src="https://github.com/user-attachments/assets/1bec6342-6d56-45c0-8507-50b61fd63ed8">
<img width="770" alt="image" src="https://github.com/user-attachments/assets/0005447a-0d27-4223-aec8-4cdcc55779bb">
![image](https://github.com/user-attachments/assets/6d48405a-5a75-4d57-be11-ca786cb1d017)
<img width="835" alt="image" src="https://github.com/user-attachments/assets/7803a118-e089-4d56-85c3-75c0b36f1281">
<img width="832" alt="image" src="https://github.com/user-attachments/assets/7b178577-517c-4eed-b541-8ae67b8c928a">

### Prueba # 3:
- Simulación de estrés del sistema usando JMeter: 40.000 solicitudes por Minuto
- Estado del sistema: Funcionamiento normal.

<img width="960" alt="image" src="https://github.com/user-attachments/assets/7b9da7c3-3545-46a4-9765-af17daaf817d">
<img width="487" alt="image" src="https://github.com/user-attachments/assets/d60f4ff2-38a3-43d2-b14c-a4b21dc73bc4">
<img width="840" alt="image" src="https://github.com/user-attachments/assets/e864afe2-4556-42e2-a501-0c549459d304">

<img width="835" alt="image" src="https://github.com/user-attachments/assets/3aa8c5ee-c7b3-4805-ada5-ffb597254bbf">
<img width="959" alt="image" src="https://github.com/user-attachments/assets/1d14d434-59d6-4f3b-85a7-9e22259e4422">
<img width="836" alt="image" src="https://github.com/user-attachments/assets/bcbefcdb-4f02-4edc-aac7-8cbc34e6a9dd">
<img width="767" alt="image" src="https://github.com/user-attachments/assets/6404cc6a-e464-4f03-b71e-c32337139347">



