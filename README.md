# Modelo de Preparación para Fármacos en Sala de Operaciones: Análisis de Alergias a la Penicilina

## Integrantes
* Daniela Contreras
* Giancarlo Rosa
* Javier de León

---

## 1. Formulación del Problema Clínico
En el entorno hospitalario de Guatemala, la falta de estandarización en el registro de datos clínicos representa un riesgo para la seguridad del paciente. Un problema crítico es el sobre-etiquetado de alergias a la penicilina en pacientes quirúrgicos. Muchas de estas etiquetas ingresan al sistema sin una verificación clínica real, lo que induce al personal a evitar antibióticos profilácticos de primera línea como la cefazolina. Como consecuencia, se recurre a medicamentos sustitutos que pueden ser menos eficaces o de mayor costo, incrementando potencialmente el riesgo de infecciones perioperatorias o reacciones secundarias inesperadas.

### Pregunta de Investigación:
¿Es posible predecir la aparición de reacciones adversas a fármacos sustitutos en pacientes etiquetados como alérgicos a la penicilina mediante el análisis de su perfil demográfico, condiciones crónicas y la duración del tratamiento?

---

## 2. Metodología y Enfoque Predictivo
El flujo de trabajo se desarrolló en un cuaderno de Jupyter dentro de Visual Studio Code. A partir de un dataset inicial de 1,000 registros, se realizó un filtrado estricto para aislar únicamente a los 344 pacientes que presentaban la etiqueta de alergia a la penicilina. 

Para evaluar la predictibilidad y encontrar el mejor modelo, se estructuró el análisis en tres iteraciones comparativas:

### Iteración 1: Random Forest con Variables Globales
* **Descripción:** Se entrenó un clasificador Random Forest utilizando la totalidad de las características del dataset, incluyendo las variables categóricas de texto tras aplicarles una codificación.
* **Resultado:** Se obtuvo una exactitud (Accuracy) de 0.54. Los errores reflejaron que la alta dispersión del texto generaba un ruido predictivo considerable.

### Iteración 2: Regresión Logística Simplificada
* **Descripción:** Se probó un enfoque lineal utilizando el modelo de Regresión Logística, limitando las variables predictoras al perfil físico directo (Edad, BMI y Género).
* **Resultado:** La exactitud disminuyó a 0.46, demostrando que una aproximación lineal no es adecuada para interpretar la distribución de estas variables.

### Iteración 3: Random Forest Optimizado y Evaluación de AUC
* **Descripción:** Se regresó al modelo de Random Forest pero aplicando ingeniería de características para normalizar la duración del tratamiento en días y restringiendo la profundidad del árbol para mitigar el sobreajuste. Se incorporó la métrica del Área Bajo la Curva ROC (AUC).
* **Resultado:** La exactitud se situó en 0.57 con un AUC de 0.56.

---

## 3. Visualización y Resultados Gráficos

El rendimiento de las iteraciones optimizadas quedó documentado mediante los siguientes entregables visuales generados en el cuaderno:

* **Matriz de Confusión (Iteración 1):** Permitió identificar visualmente la proporción de falsos positivos y falsos negativos derivados del ruido inicial en los datos.
* **Curva ROC (Iteración 3):** Muestra la capacidad de discriminación del modelo optimizado (AUC = 0.56) frente al umbral del azar.

*(Nota: Las imágenes correspondientes a 'matriz_confusion.png' y 'curva_roc_v2.png' se encuentran adjuntas en el directorio raíz de este repositorio).*

---

## 4. Conclusión
La evaluación comparativa entre los modelos lineales y basados en árboles revela que las reacciones adversas registradas en este dataset no sostienen una correlación biológica sólida o predecible con el perfil básico del paciente. 

Desde la perspectiva de la ingeniería biomédica, este comportamiento experimental aporta evidencia cuantitativa que respalda la hipótesis original: el registro actual de alergias hospitalarias presenta inconsistencias y variabilidad técnica. Esto fundamenta la necesidad de transicionar hacia sistemas clínicos integrados y protocolos validados de de-labelling preoperatorio para verificar activamente las etiquetas de alergia, optimizando la toma de decisiones en el área de cirugía.