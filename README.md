# Open University Learning Analytics Dataset (OULAD)

## Descripción general

Este repositorio documenta el **Open University Learning Analytics Dataset (OULAD)**, un conjunto de datos ampliamente utilizado en el ámbito de la analítica del aprendizaje.

El dataset contiene información anonimizada sobre:
- Cursos (módulos)
- Estudiantes
- Interacciones de los estudiantes con el Entorno Virtual de Aprendizaje (VLE)

Incluye datos de **siete módulos seleccionados**, cuyas presentaciones inician en:
- **Febrero (B)**
- **Octubre (J)**

Todos los datos están disponibles en formato **CSV** y las tablas se relacionan mediante identificadores únicos.

---

## Datos

El dataset puede descargarse desde la fuente oficial de Open University.

### Verificación de integridad
Se recomienda validar el archivo descargado mediante el uso del **checksum MD5** proporcionado.

---

## Testimonios

### Learning Analytics & Open Data Hackathon 3.0  
**University of British Columbia, Canadá**

Evento de dos días donde más de 100 participantes trabajaron con el dataset, desarrollando proyectos enfocados en:
- Comparación social
- Visualización de datos

### LAK18 Hackathon  
**Learning Analytics and Knowledge Conference (Sydney, Australia)**

El evento promovió el pensamiento multidisciplinario en torno a desafíos abiertos en analítica del aprendizaje.  
OULAD fue uno de los datasets recomendados por los organizadores.

---

## Descripción de los datos

### Esquema de base de datos

El dataset está compuesto por múltiples archivos CSV interrelacionados:

---

### courses.csv

Contiene la lista de módulos y sus presentaciones.

| Columna | Descripción |
|--------|------------|
| code_module | Identificador del módulo |
| code_presentation | Año + B (febrero) o J (octubre) |
| length | Duración en días |

Nota:
Las presentaciones tipo B y J pueden diferir estructuralmente. En algunos casos (CCC, EEE, GGG) es necesario utilizar información cruzada entre presentaciones.

---

### assessments.csv

Información sobre evaluaciones en cada módulo.

| Columna | Descripción |
|--------|------------|
| code_module | Identificador del módulo |
| code_presentation | Identificador de la presentación |
| id_assessment | ID de la evaluación |
| assessment_type | Tipo (TMA, CMA, Exam) |
| date | Días desde el inicio del curso |
| weight | Peso porcentual |

Nota:
- Los exámenes finales suelen tener peso 100%.
- La suma de otras evaluaciones también equivale a 100%.

---

### vle.csv

Describe los materiales disponibles en el entorno virtual.

| Columna | Descripción |
|--------|------------|
| id_site | Identificador del recurso |
| code_module | Código del módulo |
| code_presentation | Código de presentación |
| activity_type | Tipo de actividad |
| week_from | Semana de inicio |
| week_to | Semana de finalización |

---

### studentInfo.csv

Información demográfica y resultados de los estudiantes.

| Columna | Descripción |
|--------|------------|
| code_module | Módulo |
| code_presentation | Presentación |
| id_student | ID del estudiante |
| gender | Género |
| region | Región geográfica |
| highest_education | Nivel educativo |
| imd_band | Índice de privación |
| age_band | Rango de edad |
| num_of_prev_attempts | Intentos previos |
| studied_credits | Créditos cursados |
| disability | Declaración de discapacidad |
| final_result | Resultado final |

---

### studentRegistration.csv

Información sobre registro de estudiantes.

| Columna | Descripción |
|--------|------------|
| code_module | Módulo |
| code_presentation | Presentación |
| id_student | ID del estudiante |
| date_registration | Días respecto al inicio (puede ser negativo) |
| date_unregistration | Fecha de retiro |

Nota:
Los estudiantes que abandonan el curso tienen "Withdrawal" en su resultado final.

---

### studentAssessment.csv

Resultados de evaluaciones de estudiantes.

| Columna | Descripción |
|--------|------------|
| id_assessment | ID de evaluación |
| id_student | ID del estudiante |
| date_submitted | Fecha de entrega |
| is_banked | Transferido de otra presentación |
| score | Calificación (0–100) |

Nota:
- Puntuaciones menores a 40 se consideran reprobadas.

---

### studentVle.csv

Interacciones de estudiantes con el VLE.

| Columna | Descripción |
|--------|------------|
| code_module | Módulo |
| code_presentation | Presentación |
| id_student | ID del estudiante |
| id_site | Recurso |
| date | Día de interacción |
| sum_click | Número de interacciones |

---

## Ejemplos

### Open Data Mashup 2015

Se desarrolló un subconjunto del dataset para demostrar su uso en Londres.

Incluye:
- Documento explicativo (PDF)
- Subconjunto en formato `.Rdata`

---

## Derechos y Licencia

Este dataset está distribuido bajo la licencia:

**Creative Commons Attribution 4.0 (CC-BY 4.0)**

---

## Cómo citar

Se recomienda utilizar la siguiente referencia:

Kuzilek, J., Hlosta, M., Zdrahal, Z. (2017).  
*Open University Learning Analytics dataset*.  
Scientific Data, 4:170171.  
DOI: https://doi.org/10.1038/sdata.2017.171

---

## Contacto

Administradores del dataset:

- Jakub Kuzilek  
- Martin Hlosta  
- Zdenek Zdrahal  

Knowledge Media Institute  
The Open University  
Milton Keynes, MK7 6AA  
United Kingdom

---

## Créditos

Este repositorio reconoce y da todo el crédito a:

**The Open University**  
y al equipo del **Knowledge Media Institute (KMi)** por la creación, mantenimiento y publicación del dataset OULAD.

---

## Políticas

- Política de Cookies  
- Política de Privacidad  
- Declaración de Accesibilidad  
