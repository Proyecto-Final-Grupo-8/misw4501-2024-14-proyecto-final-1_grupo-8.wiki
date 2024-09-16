> **Nota:** Todo el codigo correspondiente al experimento se encuentra en el repositorio.

## Analisis del experimento de Integridad

Este experimento de arquitectura se centra en validar la consistencia y la capacidad de recuperación automática de un sistema de facturación distribuido, compuesto por microservicios desplegados en contenedores. El objetivo principal es garantizar que el sistema sea capaz de procesar solicitudes simultáneas de facturación de manera consistente a través de tres instancias de microservicios, utilizando un enfoque de votación. Este mecanismo de consenso compara los resultados de las instancias para detectar y suspender automáticamente aquellas que presenten fallos, evitando así la corrupción de datos. El sistema debe mantenerse operativo sin intervención manual, garantizando la integridad de los datos incluso en escenarios de carga alta.

La hipótesis principal es que, bajo condiciones de carga significativa, el sistema será capaz de procesar todas las solicitudes de manera coherente y consistente, utilizando el componente de votación para detectar y suspender instancias defectuosas. Si el componente logra asegurar que las respuestas sean comparadas correctamente y las instancias con fallos se suspendan de manera automática, se confirmará que el enfoque de consenso es eficaz. Además, se espera que las instancias suspendidas se recuperen de manera proactiva sin comprometer el flujo general de operaciones, lo que demostraría la robustez del sistema frente a fallos.

El enfoque de recuperación automática es otro pilar clave del experimento. El sistema debe ser capaz de suspender y recuperar instancias defectuosas sin que esto afecte su operatividad. Esto implica que las instancias defectuosas se detectan, se ponen en mantenimiento y se recuperan sin intervención manual, asegurando que el sistema mantenga su disponibilidad y consistencia. Si este proceso se lleva a cabo de manera fluida, se validará que la arquitectura es adecuada para entornos críticos donde la consistencia de los datos y la alta disponibilidad son esenciales.

Este experimento también busca probar la resiliencia del sistema bajo condiciones de carga alta, como las que se pueden experimentar al final de cada mes durante el proceso de facturación. Se espera que, al distribuir las solicitudes de facturación entre tres instancias, el sistema pueda manejar grandes volúmenes de solicitudes sin interrupciones ni pérdida de datos. La arquitectura de microservicios, apoyada en contenedores y mecanismos de consenso, debe permitir una recuperación rápida ante fallos y garantizar que la consistencia de los datos se mantenga en todo momento.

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
