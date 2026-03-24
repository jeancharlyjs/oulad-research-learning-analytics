# OULAD Learning Analytics Research

## 1. Introducción

Este repositorio presenta un análisis del **Open University Learning Analytics Dataset (OULAD)**, un conjunto de datos abierto desarrollado por **The Open University (Reino Unido)** a través del **Knowledge Media Institute (KMi)**. Este dataset ha sido diseñado con fines investigativos para el estudio del comportamiento académico en entornos de educación a distancia apoyados en tecnología.

La Open University es una institución líder en educación abierta y a distancia, caracterizada por el uso intensivo de plataformas virtuales de aprendizaje. En este contexto, el dataset OULAD constituye una fuente fundamental para el análisis de datos educativos, permitiendo comprender cómo los estudiantes interactúan con los contenidos digitales, cómo se desempeñan académicamente y qué factores influyen en su éxito o abandono.

---

## 2. Objetivo del repositorio

El propósito de este repositorio es desarrollar un análisis integral del dataset OULAD mediante:

- Exploración de datos educativos a gran escala  
- Análisis descriptivo del comportamiento estudiantil  
- Evaluación de factores socioeducativos y académicos  
- Modelado predictivo del rendimiento académico  
- Identificación de patrones de interacción en entornos virtuales  

Este proyecto está orientado a investigadores, docentes, analistas de datos y profesionales interesados en la **analítica del aprendizaje (Learning Analytics)** y la **educación basada en datos**.

---

## 3. Descripción del dataset

El **Open University Learning Analytics Dataset (OULAD)** contiene información anonimizada sobre:

- Estudiantes matriculados en diferentes módulos académicos  
- Características demográficas y educativas  
- Evaluaciones académicas y resultados  
- Interacciones con materiales en el entorno virtual (VLE)  

El dataset incluye datos de **siete módulos seleccionados**, con presentaciones académicas que inician en:

- **Febrero (B)**
- **Octubre (J)**

Cada presentación representa una cohorte académica distinta. Las estructuras de las presentaciones B y J pueden diferir, por lo que en algunos análisis es recomendable tratarlas por separado.

---

## 4. Estructura de los datos

El dataset está compuesto por múltiples archivos CSV interrelacionados mediante identificadores únicos. A continuación, se describen los principales:

### 4.1 courses.csv
Contiene la información de los módulos y sus presentaciones.

- code_module: identificador del módulo  
- code_presentation: año y tipo de presentación (B o J)  
- length: duración del módulo en días  

---

### 4.2 assessments.csv
Describe las evaluaciones académicas.

- id_assessment: identificador de la evaluación  
- assessment_type: tipo (TMA, CMA, Exam)  
- date: fecha relativa al inicio del curso  
- weight: peso porcentual  

Permite analizar la estructura de evaluación y su impacto en el rendimiento.

---

### 4.3 studentInfo.csv
Contiene variables demográficas y resultados académicos.

- género, región, edad  
- nivel educativo previo  
- intentos anteriores  
- créditos cursados  
- resultado final  

Este archivo es clave para análisis de equidad, segmentación y desempeño.

---

### 4.4 studentRegistration.csv
Información sobre la inscripción y abandono.

- fecha de registro  
- fecha de retiro (si aplica)  

Permite estudiar la deserción estudiantil.

---

### 4.5 studentAssessment.csv
Resultados de evaluaciones individuales.

- fecha de entrega  
- calificación (0–100)  
- estado de transferencia  

Fundamental para análisis de rendimiento académico.

---

### 4.6 vle.csv
Describe los recursos disponibles en el entorno virtual.

- tipo de actividad (pdf, html, etc.)  
- planificación temporal del recurso  

---

### 4.7 studentVle.csv
Registra la interacción de los estudiantes con el VLE.

- número de clics por día  
- uso de recursos  

Este archivo es central para medir el compromiso (engagement) estudiantil.

---

## 5. Enfoque metodológico

El análisis se desarrolla en tres niveles:

### 5.1 Análisis descriptivo
- Caracterización de estudiantes  
- Distribución de variables  
- Patrones de interacción  

### 5.2 Análisis inferencial
- Relación entre variables académicas y demográficas  
- Evaluación de significancia estadística  

### 5.3 Modelado predictivo
- Predicción del rendimiento académico  
- Detección temprana de abandono  
- Clasificación de estudiantes según riesgo  

---

## 6. Herramientas y tecnologías

El proyecto utiliza:

- Python (pandas, numpy, scikit-learn, matplotlib, seaborn)  
- R (tidyverse, ggplot2, modelos estadísticos)  
- Jupyter Notebooks  
- Técnicas de aprendizaje automático y análisis estadístico  

---

## 7. Uso del dataset

Debido al tamaño del dataset, los archivos completos **no se incluyen en este repositorio**.

El dataset puede descargarse desde la fuente oficial:

https://analyse.kmi.open.ac.uk/open_dataset

Se recomienda trabajar con subconjuntos o particiones del dataset para facilitar su procesamiento.

---

## 8. Aplicaciones del proyecto

Este repositorio puede ser utilizado para:

- Investigación en educación  
- Desarrollo de modelos de predicción académica  
- Análisis de abandono estudiantil  
- Diseño de políticas educativas basadas en datos  
- Formación en ciencia de datos aplicada a educación  

---

## 9. Licencia

El dataset OULAD se distribuye bajo licencia:

Creative Commons Attribution 4.0 (CC-BY 4.0)

---

## 10. Citación

Kuzilek, J., Hlosta, M., Zdrahal, Z. (2017).  
Open University Learning Analytics dataset.  
Scientific Data, 4:170171.  
https://doi.org/10.1038/sdata.2017.171

---

## 11. Créditos

Este proyecto reconoce y otorga todos los créditos a:

**The Open University**  
**Knowledge Media Institute (KMi)**  

Autores del dataset:
- Jakub Kuzilek  
- Martin Hlosta  
- Zdenek Zdrahal  

---

## 12. Consideraciones éticas

El dataset es anonimizado y su uso debe estar orientado a fines académicos, investigativos y educativos, respetando principios éticos en el manejo de datos.

---
