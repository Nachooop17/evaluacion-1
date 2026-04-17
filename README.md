# 🎬 Clasificación de Sentimientos - IMDB Dataset (Deep Learning)

## Descripción del Proyecto
Este repositorio contiene la Evaluación Parcial N° 1 para la asignatura de Fundamentos de Deep Learning. 
El objetivo principal es implementar una Red Neuronal Artificial (Perceptrón Multicapa - MLP) utilizando TensorFlow/Keras para resolver un problema práctico de clasificación de texto: determinar si una reseña de película en el dataset de IMDB es positiva o negativa.

## Estructura del Repositorio
* `Evaluacion_DeepLearning.ipynb`: Cuaderno de Jupyter (Google Colab) con el código fuente, preprocesamiento de datos (TF-IDF), arquitectura del modelo, optimización (Dropout) y evaluación de métricas.
* `README.md`: Este archivo con la documentación del proyecto.

## Requisitos Previos
Para ejecutar este proyecto, no es necesario instalar software pesado localmente, ya que está diseñado para ejecutarse directamente en la nube. Solo necesitas:
* Una cuenta de Google para acceder a [Google Colab](https://colab.research.google.com/).
* El archivo de datos original `IMDB Dataset.csv`.

## Instrucciones de Ejecución
Siga estos pasos para reproducir el preprocesamiento, el entrenamiento y la evaluación de los modelos:

1. **Abrir el Entorno:** * Descargue el archivo `.ipynb` de este repositorio y súbalo a su cuenta de Google Colab, o haga clic en el botón "Open in Colab" si instaló la extensión en GitHub.
2. **Cargar los Datos:** * En la interfaz de Google Colab, abra el panel lateral izquierdo y haga clic en el ícono de la carpeta ("Archivos").
   * Suba el archivo `IMDB Dataset.csv` al entorno de sesión. Tenga en cuenta que dependiendo de su conexión, la carga de este archivo de 50.000 registros puede demorar un par de minutos.
3. **Ejecutar el Código:**
   * En el menú superior de Colab, seleccione `Entorno de ejecución` > `Ejecutar todo` (o presione `Ctrl + F9`).
   * El cuaderno se ejecutará de forma secuencial, mostrando:
     - El balanceo y vectorización del texto.
     - El entrenamiento del Modelo Base.
     - El entrenamiento del Modelo Optimizado (incluye técnicas para mitigar el sobreajuste).
     - Los gráficos comparativos de *Loss* y *Accuracy*.
     - El cuadro resumen final con las métricas (*Accuracy, Precision, Recall, F1-Score*).

## Autor
* **Ignacio** ```

***

### 💡 Un tip extra para GitHub:
Recuerda que la rúbrica también evalúa el trabajo continuo. Menciona que debes **"Usar mensajes descriptivos en commits para facilitar la revisión"**[cite: 131]. 

En lugar de subir todo de golpe al final con un mensaje que diga *"Subiendo archivos"*, intenta subir tu cuaderno un par de veces a medida que avanzas, usando mensajes como:
* *"Initial commit: Carga y preprocesamiento de datos IMDB"*
* *"Add: Arquitectura base del MLP y funciones de activación"*
* *"Update: Integración de Dropout y gráficos comparativos"*

Con esto y tu Colab listo, ¡tienes el 30% del encargo asegurado! ¿Quieres que revisemos cómo enfocar los 10 minutos de la defensa oral?
