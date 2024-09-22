> **Nota:** Todo el codigo correspondiente al experimento se encuentra en el repositorio.
## Analisis del experimento
Este experimento tiene como objetivo evaluar la capacidad del sistema de llamadas para manejar grandes volúmenes de tráfico sin comprometer su rendimiento. El sistema se basa en una arquitectura de microservicios, un balanceador de carga y un mecanismo de autoescalado que permite el crecimiento horizontal en función de la demanda.

Además de verificar que el sistema puede mantener su rendimiento durante picos de tráfico, el experimento busca determinar los límites exactos que disparan el autoescalado y generan nuevas instancias. Esto ayudará a identificar cuántas instancias adicionales son necesarias para mantener un rendimiento óptimo en situaciones de alta demanda.

Hipótesis: El sistema es capaz de gestionar hasta 5000 consultas por minuto, manteniendo un tiempo de respuesta inferior a 3 segundos. El balanceador de carga distribuirá eficazmente las solicitudes entre las instancias del servicio de llamadas, mientras que el autoescalado se activará automáticamente para generar nuevas instancias en función de la carga.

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
<img width="771" alt="image" src="https://github.com/user-attachments/assets/c56dc7f0-07fb-4df7-9028-e17db6195102">
<img width="766" alt="image" src="https://github.com/user-attachments/assets/92b7010f-925a-40b8-bcf8-2f03d566bf37">
![image](https://github.com/user-attachments/assets/23374c63-32e5-4108-84c1-ae0ccc5b4805)
![image](https://github.com/user-attachments/assets/acc337e0-0cda-480b-b3b5-697d91ac7bff)
<img width="835" alt="image" src="https://github.com/user-attachments/assets/c57d8431-2cda-4449-a59f-f4ce9ec6ad42">


