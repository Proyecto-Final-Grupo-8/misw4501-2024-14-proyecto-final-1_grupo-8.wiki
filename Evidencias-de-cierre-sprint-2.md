# Burndown chart
![image](https://github.com/user-attachments/assets/dfb60985-9157-4eda-aaae-f9a8822a54f2)
 
## Líneas en el gráfico:
### **Línea roja (Trabajo restante):** 
Representa la cantidad de puntos de historia que aún quedan por completar durante el sprint. Esta línea debería ir descendiendo a medida que se completan las tareas.
### **Línea gris (Línea de guía):** 
Representa la tasa de trabajo ideal o progresión lineal, que indica cómo debería estar disminuyendo el trabajo restante de manera constante si todo el sprint avanzara de forma uniforme.

## Análisis del progreso:
### **Estado inicial:**
La línea roja, que representa el trabajo restante, comienza alrededor de los 60 puntos de historia, que era la carga de trabajo total planificada para este sprint.

### **Progreso:**
Durante la mayor parte del sprint (del 23 de octubre al 2 de noviembre), la línea roja permanece plana en el nivel inicial, lo que indica que no hubo una actualización constante en el tablero, lo cual indica que las tareas no se marcaron como "finalizadas" o que el progreso no se registró en el gráfico.

### **Finalización:**
El 3 de noviembre, la línea roja cae repentinamente a cero, lo que indica que todo el trabajo restante se completó al final del sprint. Esta es una desviación significativa de la trayectoria ideal de reducción de tareas que muestra la línea guía gris, que representa una disminución constante en los puntos de historia si el trabajo se completara de manera constante durante todo el sprint.

# Velocity chart
![image](https://github.com/user-attachments/assets/32b21cda-5245-4840-86f6-8179d0040960)

## Barras en el gráfico:
### **Barra gris (Confirmado):**
Representaría el número de puntos de historia planificados o confirmados al inicio del sprint. 
### **Barra verde (Completado):**
Muestra la cantidad de puntos de historia completados al final del sprint. En este gráfico, la barra verde está en 60 puntos de historia, lo que indica que el equipo completó 60 puntos durante el sprint.

## Análisis del gráfico:
### **Sprint 1 (Tablero Sprint 1) :**
* **Confirmado (Planificado) :**

No hubo una planificación ni se confirmaron formalmente puntos para el Sprint 1, como lo indica la ausencia de la barra gris.

* **Completado :**

La barra verde muestra que se completó aproximadamente 60 puntos de historia a pesar de no haberse confirmado formalmente esta carga de trabajo al comienzo. Esto se debio a que se agregaron o confirmaron tareas durante el sprint o que se realizó el trabajo sin una planificación inicial.

### **Sprint 2 (Tablero Sprint 2) :**
* **Confirmado (Planificado) :**

Para el Sprint 2, se confirmaron alrededor de 60 puntos de historia al inicio, como lo muestra la barra gris.

* **Completado :**

La barra verde coincide con la cantidad confirmada, lo cual indica que se completó todo el trabajo planificado. Se ve un sprint más equilibrado en el que se ejecutaron por completo las tareas planificadas.


# Value chart 
![image](https://github.com/user-attachments/assets/d40179e4-b3ec-4e45-917b-66f1b8019f87)

## Análisis del progreso:
### **Inicio del Sprint:**
Al comenzar el sprint, había 7 incidentes por resolver. Esto se muestra con la línea roja en la parte superior, que representa el "trabajo restante" o los incidentes que aún no han sido resueltos.
### **Progreso Durante el Sprint:**
Durante casi todo el sprint (del 23 de octubre al 2 de noviembre), la línea roja se mantiene recta en la parte superior, lo cual indica que no se resolvieron incidentes en esos días. Esto significa que no se actualizó el progreso diariamente.
### **Resolución Final:**
El 3 de noviembre, la línea roja desciende abruptamente hasta cero. Esto muestra que todos los incidentes fueron resueltos de golpe al final del sprint, en vez de solucionarse poco a poco durante el periodo, debido a que no hubo una actualización diaria del tablero.
### **Línea Ideal (Gris):**
La línea gris representa un ritmo de trabajo ideal, en el cual los incidentes se resolverían de forma constante y gradual a lo largo del sprint. Esto permitiría ver una disminución progresiva en la cantidad de incidentes. Sin embargo, la línea roja (real) no sigue este patrón y se mantiene plana hasta el final, lo que indica un retraso en la resolución de incidentes o poca actualización del tablero a lo largo del sprint.

# Releaseburndown chart 

# Codecoverage chart
![image](https://github.com/user-attachments/assets/30ef117c-d4a1-4dab-a9fc-9bcc5f82d492)

## **issueDetail**
### **Statements:** 
47.91%, lo cual es bajo, indicando que muchas instrucciones en este archivo no están siendo probadas.
### **Branches:**
47.91%, con solo el 28.57% de cobertura en ramas, lo cual es bastante bajo y sugiere que las condiciones no se están evaluando exhaustivamente.
### **Functions:**
38.46%, indicando que la mayoría de las funciones en este archivo no están cubiertas por pruebas.
### **Lines:**
48.9%, en línea con los statements. En general, este archivo tiene la cobertura más baja y debería ser priorizado para mejorar la cobertura de pruebas, especialmente en branches y funciones.

## **login**
### **Statements:**
85.18%, una buena cobertura en comparación con los otros archivos.
### **Branches:**
75%, lo cual es bastante sólido. Esto muestra que la mayoría de las estructuras condicionales están siendo probadas en diferentes escenarios.
### **Functions:**
100%, excelente cobertura de funciones. Todas las funciones en este archivo están cubiertas por pruebas.
### **Lines:**
85.18%, consistente con los statements. Este archivo tiene la cobertura más alta entre todos, lo que sugiere que ha sido exhaustivamente probado y es probablemente más confiable.

## **register**
### **Statements:**
57.81%, indicando que casi la mitad de las instrucciones no están cubiertas.
### **Branches:**
43.47%, bajo en comparación con login, lo que significa que muchas condiciones no están siendo evaluadas.
### **Functions:**
83.33%, lo cual es decente, con la mayoría de las funciones cubiertas.
### **Lines:**
57.81%, en línea con los statements. Este archivo también tiene margen para mejorar, particularmente en la cobertura de branches y statements.

# Retrospectiva
[Miro](https://miro.com/app/board/uXjVLQRGe4E=/?share_link_id=339425080507)

![image](https://github.com/user-attachments/assets/d181e701-ee6c-419d-9605-ddfcfd7ce775)

Como aprendizajes para el proximo sprint tenemo:
1. **Actualización Diaria de Progreso:**
Asegurarnos de que todos los miembros del equipo actualicen su trabajo diariamente para reflejar el progreso en tiempo real.

2. **Priorización Efectiva:**
Revisar y confirmar que todas las tareas prioritarias estén bien definidas desde el inicio del sprint.

3. **Definir los tiempos de entrega de las tareas:**
Tener tiempos de entrega claros ayuda a establecer expectativas y facilita la planificación. Esto puede mejorar la previsibilidad y la gestión de las tareas dentro del sprint.
