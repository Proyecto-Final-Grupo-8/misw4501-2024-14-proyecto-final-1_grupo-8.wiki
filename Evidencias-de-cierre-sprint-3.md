# Burndown chart
![image](https://github.com/user-attachments/assets/1a09787c-d549-4985-a259-a37579dde5f9)
 
## Líneas del gráfico:
### **Línea roja (Alcance del trabajo):** 
Muestra la cantidad real de trabajo pendiente en puntos de historia.

### **Línea gris (Directriz):** 
Representa la evolución ideal del sprint, es decir, cómo debería reducirse el trabajo pendiente de manera constante a lo largo del tiempo para completar el sprint exitosamente.

## Análisis del progreso:
### **Inicio lento:**
* **Progreso lento inicial:**
Durante la mayor parte del sprint (del 4 de noviembre al 20 de noviembre aproximadamente), no se observa ninguna disminución en la línea roja. Esto indica que no se avanzó significativamente en la resolución de puntos de historia durante este período.
* **Progreso abrupto al final:**
Hacia el final del sprint (cerca del 22 o 23 de noviembre), se produce una caída drástica en la línea roja. Esto sugiere que la mayoría del trabajo pendiente se completó en un solo esfuerzo o en los últimos días del sprint.

# Velocity chart
![image](https://github.com/user-attachments/assets/c7577cff-1f84-4d7d-9175-971b065543fb)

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

### **Sprint 3 (Tablero Sprint 3) :**
* **Confirmado (Planificado) :**

Para el Sprint 3, se confirmaron alrededor de 66 puntos de historia al inicio, como lo muestra la barra gris.

* **Completado :**

Al igual que el Sprint 2, este sprint muestra que se cumplió con lo planificado, demostrando consistencia en el desempeño.

# Value chart 
![image](https://github.com/user-attachments/assets/1d332237-6b98-4ae4-ae25-e1f6621f23ec)

## Análisis del progreso:
### **Cumplimiento del objetivo:**
Se logró resolver todas las incidencias planificadas (trabajo completado = alcance del trabajo). Esto refleja un buen resultado final.

### **Retraso en el inicio:**
La falta de progreso significativo en la primera mitad del sprint sugiere que se pudo estar enfrentando problemas de organización o priorización de tareas.

## **Desviación de la directriz:**
La línea verde del trabajo completado está significativamente por debajo de la directriz ideal (línea azul) durante la mayor parte del sprint, lo que refleja una acumulación de trabajo hacia el final.

# Releaseburndown chart 

# Codecoverage chart
![image (7)](https://github.com/user-attachments/assets/28a7fcd2-05bf-48cd-8661-e463aaa655b8)

## **Cobertura General del Proyecto:**
* 61.46% de las líneas de código están cubiertas por pruebas.
* 45.36% de las decisiones lógicas (como if o else) están probadas.
* 61.42% de las funciones han sido ejecutadas durante las pruebas.

## **Por Archivos:**
* **DashboardAccess:** El mejor cubierto, con 81.7% de las líneas probadas. Solo faltan algunos casos específicos.
* **issueDetail:** Tiene menos cobertura, con solo 47.68% de las líneas probadas. Se necesitan más pruebas aquí.
* **login:** Buen trabajo, con 85.18% de las líneas probadas y todas las funciones testeadas.
* **register:** Cobertura aceptable, pero aún faltan algunas condiciones (if/else) por cubrir.

## **En resumen:**
El proyecto tiene buena cobertura en algunos archivos, pero hay áreas como issueDetail y las decisiones lógicas (branches) que necesitan más pruebas para mejorar la calidad.

# Retrospectiva
[Miro](https://miro.com/app/board/uXjVLQRGe4E=/?share_link_id=339425080507)

![image](https://github.com/user-attachments/assets/74b311aa-7adb-4f6a-81a4-f4952db1b07c)

Como aprendizajes para el proximo sprint tenemo:
1. **Actualización Diaria de Progreso:**
Asegurarnos de que todos los miembros del equipo actualicen su trabajo diariamente para reflejar el progreso en tiempo real.

2. **Mejorar el proceso de integración continua al código durante la semana:**
Revisar el flujo actual de CI/CD y garantizar que todos los miembros del equipo estén capacitados para seguir el proceso.

3. **Definir los tiempos de entrega de las tareas:**
Tener tiempos de entrega claros ayuda a establecer expectativas y facilita la planificación. Esto puede mejorar la previsibilidad y la gestión de las tareas dentro del sprint.

4. **Implementar las pruebas de cada implementación que hagamos:**
Implementar un marco de pruebas automatizadas para cada módulo entregado. Asignar a responsables de pruebas dentro del equipo.