> **Nota:** Todo el codigo correspondiente al experimento se encuentra en el repositorio.

| Tareas a realizar | Estado |Comentario|
|-------------------|----------------------------|---------------|
| Configuración de entornos y contenedores Docker para despliegue de los microservicios | Completado |El sistema se encuentra ejecuntado sin problemas|
| Implementación del componente Voting en el servicio Receptor para validar la consistencia | Completado |Se a completado y generado la lógica para inducir al fallo|
| Pruebas de validación y comportamiento de las instancias| Completado | Se han creado pruebas básicas del comportamiento |
| Desarrollo de scripts de prueba de carga utilizando JMeter | En desarrollo | |
| Documentación del experimento y conclusiones | En desarrollo ||
| Análisis de resultados y ajustes en la arquitectura según el comportamiento bajo carga | En desarrollo ||

## Ejecución del Experimento

El experimento fue diseñado con docker para facilitar el despliegue y ejecución de todos los componentes.

### **Paso a Paso:**
### 1. Usando git clone el repositorio:
```git
git clone https://github.com/dcorread/misw4501-2024-14-proyecto-final-1_grupo-8.git
```

### 2. Seleccione el directorio "Experimento_Voting"
```CMD
 cd Experimento_Voting
```

### 3. Despliegue los contenedores de Docker
```CMD
docker-compose up --build
```

### 4. La aplicación se desplegara localmente en el puerto 5000, lo que nos permite empezar a enviar solicitudes HTTP:

Enviando un requerimiento de tipo POST : http://localhost:5000/SolicitudFactura/{{$randomInt}} y con una configuration especifica del body podemos simular multiples comportamientos:

 * Simular el fallo en el Gestor de Facturación 1
 ```JSON
 {
     "Comportamiento":"Falla GestorFacturacion1"
 }
 ```
 * Simular el fallo en el Gestor de Facturación 2
 ```JSON
 {
     "Comportamiento":"Falla GestorFacturacion2"
 }
 ```
 * Simular el fallo en el Gestor de Facturación 3
 ```JSON
 {
     "Comportamiento":"Falla GestorFacturacion3"
 }
 ```

 * Simular el fallo en varios  Gestores de Facturación

 ```JSON
 {
     "Comportamiento":"Falla GestorFacturacion1 y GestorFacturacion2"
 }
 ```

 * Simular el fallo en el todo el sistema
 ```JSON
 {
     "Comportamiento":"Falla GestorFacturacion1, GestorFacturacion2 y GestorFacturacion3"
 }
 ```
 * Simular el comportamiento Correcto del sistema
 ```JSON
 {
     "Comportamiento":""
 }
 ```

Para consultar que el sistema esta funcionando podemos enviar una solicitud de tipo GET: http://localhost:5000/
 ```JSON
{
    "message": "API Funcionando"
}
 ```
Pasar consultar el resultado del proceso de la colaSolicitudes, enviar una solicitud de tipo GET : http://localhost:5000/ConsultaTarea/<<id_Tarea>> utilizando el ID de la tarea recibido en la solicitud POST.
 ```JSON
{
    "message": "Solicitud enviada",
    "task_id": "70ff66ec-cd3d-43b5-80ed-8e4b9bcda162"
}
 ```

## Pruebas del sistema

Actualmente se continua trabajando en la configuración de las pruebas que nos permita poner a prueba la hipótesis planteada

## Recopilación de Datos

A la espera de los resultado de las pruebas

## Conclusiones

A la espera de los resultado de las pruebas
