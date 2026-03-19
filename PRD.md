# PRD – Módulo 4.1: Machine Learning en Ciencia de Materiales

## 1. Resumen

El Módulo 4.1: Machine Learning en Ciencia de Materiales tiene como propósito formar a estudiantes o investigadores en el uso de técnicas de aprendizaje automático aplicadas al análisis, predicción e interpretación de propiedades de materiales.

El módulo busca cerrar la brecha entre el desarrollo de herramientas de inteligencia artificial y su implementación efectiva en problemas reales de ciencia de materiales, integrando conceptos teóricos, acceso a bases de datos, análisis exploratorio, featurización y modelado.

La propuesta combina contenidos conceptuales con ejercicios prácticos progresivos en notebooks de Jupyter, utilizando un stack tecnológico moderno en Python. Está orientado a desarrollar competencias en adquisición, limpieza, representación, modelado y evaluación de datos de materiales provenientes tanto de simulaciones computacionales como de resultados experimentales.

---

## 2. Problema que Resuelve

En ciencia de materiales existe una creciente disponibilidad de datos generados por simulaciones de primeros principios, dinámica molecular, caracterización experimental y bases de datos públicas. Sin embargo, en muchos contextos académicos y de investigación persiste una brecha entre:

- la disponibilidad de datos,
- la comprensión de pipelines modernos de aprendizaje automático,
- la capacidad de aplicar modelos útiles e interpretables a problemas de materiales.

Este módulo responde a la necesidad de capacitar a los participantes para transformar datos fisicoquímicos y estructurales en conocimiento accionable mediante minería de datos y machine learning.

---

## 3. Objetivo General

Capacitar al estudiante en la identificación, formulación y resolución de problemas de ciencia de materiales mediante técnicas de aprendizaje automático, desde la adquisición y preparación de datos hasta el entrenamiento, evaluación e interpretación de modelos predictivos.

---

## 4. Objetivos Específicos

- Introducir la relación entre ciencia de materiales, datos e inteligencia artificial.
- Comprender las principales tareas de ML aplicadas a materiales: regresión, clasificación y reducción de dimensionalidad.
- Familiarizar al estudiante con el ecosistema Python para ciencia de datos y materiales.
- Desarrollar habilidades de consulta programática de bases de datos de materiales.
- Aplicar técnicas de limpieza, análisis exploratorio y preparación de datos.
- Implementar procesos de featurización usando Matminer.
- Construir y evaluar modelos clásicos de machine learning con scikit-learn.
- Integrar todos los componentes en ejercicios progresivos y un proyecto final.

---

## 5. Alcance

### Incluye

- Desarrollo de contenidos teórico-prácticos.
- Uso de notebooks en formato `.ipynb`.
- Ejercicios guiados y progresivos.
- Aplicación de herramientas de acceso a bases de datos de materiales.
- Implementación de pipelines clásicos de ML.
- Introducción a interpretabilidad básica del modelo.

### No incluye

- Entrenamiento de modelos de deep learning (al menos por ahora).
- Despliegue de modelos en producción.
- Infraestructura distribuida o cómputo a gran escala.
- Desarrollo de interfaces web para consumo del modelo.
- Cobertura avanzada de química computacional más allá del uso de datasets derivados.

---

## 6. Perfil del Usuario Objetivo

Este módulo está dirigido a:

- estudiantes de licenciatura o posgrado en ciencia de materiales, física, química, nanociencias, ingeniería o ciencia de datos;
- investigadores en formación interesados en aplicar IA a materiales;
- usuarios con conocimientos básicos de Python y manejo general de notebooks.

### Prerrequisitos deseables

- nociones básicas de programación en Python;
- familiaridad general con conceptos científicos cuantitativos;
- conocimientos introductorios de ciencia de materiales.

---

## 7. Resultados de Aprendizaje Esperados

Al finalizar el módulo, el participante será capaz de:

1. Explicar cómo se conectan los datos de materiales con técnicas de aprendizaje automático.
2. Diferenciar problemas de regresión, clasificación y reducción de dimensionalidad en materiales.
3. Consultar y organizar datos provenientes de repositorios como Materials Project, OQMD y AFLOW.
4. Limpiar, escalar y explorar conjuntos de datos de materiales.
5. Aplicar técnicas de featurización sobre fórmulas y estructuras cristalinas.
6. Entrenar modelos clásicos de ML y evaluar su desempeño con métricas apropiadas.
7. Interpretar parcialmente el comportamiento del modelo mediante herramientas como SHAP.
8. Integrar un flujo de trabajo reproducible de principio a fin en Jupyter Notebook.

---

## 8. Duración del Módulo

Duración total estimada: 12 horas

- 7 horas de contenido teórico-práctico
- 5 horas de práctica aplicada

---

## 9. Diseño Curricular del Módulo

## Unidad I. Ciencia de Materiales y Datos

**Duración:** 2 horas

### Propósito

Introducir el contexto disciplinar y la relevancia del uso de datos e IA en ciencia de materiales.

### Contenidos

- Introducción a la ciencia de materiales:
  - estructura,
  - propiedades,
  - procesamiento.
- Generación de datos:
  - rama computacional: DFT, simulaciones atomísticas, dinámica molecular;
  - rama experimental: síntesis, caracterización física y química.
- Conexión entre ML y ciencia de materiales:
  - predicción de propiedades,
  - aceleración del descubrimiento de materiales.
- Tareas principales en ML aplicado a materiales:
  - regresión,
  - clasificación,
  - reducción de dimensionalidad.
- Visualización de espacios químicos complejos mediante:
  - PCA,
  - t-SNE.

### Entregable esperado

Notebook introductorio con ejemplos conceptuales de problemas de ML en materiales.

---

## Unidad II. Herramientas y Modelos Clásicos

**Duración:** 2 horas

### Propósito

Presentar las herramientas fundamentales del ecosistema Python y el pipeline de modelado.

### Contenidos

- Ecosistema Python:
  - scikit-learn como motor principal de modelado.
- Modelos fundamentales:
  - regresión lineal,
  - random forest,
  - máquinas de soporte vectorial.
- Pipeline de ML:
  - carga de datos,
  - limpieza,
  - featurización,
  - entrenamiento,
  - evaluación.
- Métricas de desempeño:
  - MAE,
  - RMSE,
  - R².
- Interpretabilidad:
  - introducción a SHAP.

### Entregable esperado

Notebook con un pipeline básico de entrenamiento y evaluación.

---

## Unidad III. Bases de Datos y Gestión

**Duración:** 1 hora

### Propósito

Capacitar al estudiante en el acceso y manipulación programática de datasets de materiales.

### Contenidos

- Fuentes de datos:
  - Materials Project,
  - OQMD,
  - AFLOW.
- Consultas programáticas:
  - uso de APIs,
  - uso de MPRester.
- Manipulación de estructuras con pymatgen.
- Gestión de datos con Pandas:
  - construcción de DataFrames,
  - indexación,
  - filtrado químico,
  - selección y organización de propiedades.

### Entregable esperado

Notebook de consulta y armado de dataset inicial.

---

## Unidad IV. Análisis Exploratorio de Datos

**Duración:** 1 hora

### Propósito

Desarrollar capacidades de inspección, limpieza y entendimiento preliminar del conjunto de datos.

### Contenidos

- Calidad del dato en ciencia de materiales.
- Visualización estadística con:
  - Matplotlib,
  - Seaborn.
- Herramientas:
  - histogramas,
  - diagramas de dispersión,
  - heatmaps.
- Métricas exploratorias:
  - correlaciones,
  - distribuciones de propiedades.
- Limpieza técnica:
  - manejo de valores faltantes,
  - detección de outliers,
  - escalamiento,
  - normalización.

### Entregable esperado

Notebook de EDA con visualizaciones y decisiones de limpieza documentadas.

---

## Unidad V. Featurización con Matminer

**Duración:** 1 hora

### Propósito

Transformar información química y estructural en representaciones numéricas aptas para modelos de ML.

### Contenidos

- Concepto de featurización.
- Descriptores principales en Matminer:
  - `ElementProperty`,
  - `Stoichiometry`,
  - `DensityFeatures`.
- Estrategias de selección de características:
  - reducción de redundancia,
  - pertinencia física,
  - preparación para modelado.

### Entregable esperado

Notebook con generación de descriptores sobre fórmulas o estructuras.

---

## 10. Plan de Ejercicios Prácticos

Duración total: 5 horas

Los ejercicios se implementarán en formato `.ipynb` con complejidad gradual.

### Ejercicio 1. Nivel Básico

**Tema:** Predicción del módulo de Young en estructuras homonucleares

#### Objetivo

Comprender el flujo mínimo de un problema de regresión en ciencia de materiales.

#### Competencias

- carga de datos,
- partición train/test,
- entrenamiento básico,
- interpretación inicial de métricas.

#### Producto

Notebook introductorio con regresión simple.

---

### Ejercicio 2. Nivel Intermedio

**Tema:** Predicción de energías de formación en óxidos de transición

#### Objetivo

Incorporar featurización con Matminer y evaluación más robusta de desempeño.

#### Competencias

- uso de descriptores de estequiometría,
- limpieza y selección de variables,
- comparación de modelos clásicos.

#### Producto

Notebook intermedio con pipeline de features y entrenamiento.

---

### Ejercicio 3. Nivel Avanzado / Proyecto Final

**Tema:** Clasificación de estabilidad y predicción de propiedades en compuestos ternarios complejos

#### Objetivo

Integrar un flujo completo de trabajo de ciencia de datos aplicado a materiales.

#### Competencias

- obtención y consolidación de dataset,
- limpieza avanzada,
- selección de características,
- validación cruzada,
- ajuste de hiperparámetros con `GridSearchCV`,
- evaluación de clasificación y/o regresión.

#### Producto

Notebook final integrador con resultados, interpretación y conclusiones.

---

## 11. Requisitos Funcionales

### RF-01
El módulo debe proporcionar una introducción clara al papel del machine learning en ciencia de materiales.

### RF-02
El módulo debe incluir una explicación aplicada de las tareas de regresión, clasificación y reducción de dimensionalidad.

### RF-03
El módulo debe incorporar ejercicios reproducibles en Jupyter Notebook.

### RF-04
El módulo debe usar Python 3.x como lenguaje base.

### RF-05
El módulo debe integrar herramientas de acceso a bases de datos de materiales mediante APIs.

### RF-06
El módulo debe permitir el uso de pandas para la organización y transformación de datos.

### RF-07
El módulo debe incluir un flujo de limpieza y preparación de datos.

### RF-08
El módulo debe utilizar descriptores de Matminer para representar materiales numéricamente.

### RF-09
El módulo debe implementar al menos tres modelos clásicos de machine learning.

### RF-10
El módulo debe evaluar el rendimiento del modelo mediante métricas estándar.

### RF-11
El módulo debe incluir al menos una introducción a interpretabilidad del modelo.

### RF-12
El módulo debe culminar con un ejercicio integrador de complejidad avanzada.

---

## 12. Requisitos No Funcionales

### RNF-01 Reproducibilidad
Todos los notebooks deben ejecutarse de manera reproducible con dependencias documentadas.

### RNF-02 Claridad Didáctica
Los notebooks y materiales deben incluir explicaciones suficientes para un usuario con nivel intermedio de Python.

### RNF-03 Modularidad
Cada unidad debe poder utilizarse de forma independiente, aunque mantenga coherencia con el flujo general.

### RNF-04 Escalabilidad Académica
El módulo debe permitir futuras extensiones hacia deep learning, grafos o modelado avanzado.

### RNF-05 Legibilidad
El código debe estar comentado y organizado para facilitar mantenimiento y reutilización.

---

## 13. Stack Tecnológico

### Lenguaje

- Python 3.x

### Entorno de trabajo

- Jupyter Notebook (`.ipynb`)

### Librerías principales

- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- pymatgen
- matminer
- mp-api o MPRester

### Librerías opcionales

- shap
- scipy
- joblib

---

## 14. Flujo Pedagógico y Técnico

El flujo esperado del módulo sigue la siguiente secuencia:

1. comprensión del problema de materiales;
2. obtención de datos;
3. organización y limpieza;
4. análisis exploratorio;
5. featurización;
6. entrenamiento del modelo;
7. evaluación;
8. interpretación;
9. comunicación de resultados.

Este flujo se implementará en notebooks autocontenidos, con una progresión que va de ejemplos guiados a un proyecto final integrador.

---

## 15. Entregables

Los entregables mínimos del módulo serán:

- programa estructurado del módulo;
- conjunto de notebooks por unidad;
- notebook de ejercicio básico;
- notebook de ejercicio intermedio;
- notebook de proyecto final;
- guía de instalación del entorno;
- dataset de ejemplo o scripts de descarga;
- rúbrica o criterios de evaluación para prácticas.

---

## 16. Criterios de Aceptación

El módulo se considerará correctamente diseñado si cumple con lo siguiente:

1. Existe cobertura explícita de las cinco unidades definidas.
2. Los contenidos teóricos están conectados con ejemplos prácticos.
3. Los notebooks pueden ejecutarse sin errores críticos bajo un entorno documentado.
4. Los estudiantes pueden entrenar al menos un modelo de regresión y uno de clasificación.
5. Se utilizan datos reales o representativos de ciencia de materiales.
6. Al menos un ejercicio utiliza Matminer para featurización.
7. Al menos un ejercicio emplea evaluación formal con métricas cuantitativas.
8. El proyecto final integra limpieza, selección de características y validación cruzada.
9. El contenido mantiene coherencia entre objetivos, actividades y resultados esperados.

---

## 17. Riesgos y Consideraciones

### Riesgo 1
Dificultad de instalación de dependencias como pymatgen o matminer.

**Mitigación:**
Proporcionar archivo `requirements.txt` o entorno conda.

### Riesgo 2
Curva de aprendizaje alta para estudiantes sin base sólida en ciencia de materiales.

**Mitigación:**
Incluir una introducción conceptual suficiente y datasets simplificados.

### Riesgo 3
Dependencia de APIs externas y cambios en repositorios.

**Mitigación:**
Conservar datasets de respaldo locales para las prácticas.

### Riesgo 4
Alta dimensionalidad o ruido en datasets reales.

**Mitigación:**
Seleccionar casos didácticos controlados antes de avanzar a escenarios complejos.

---

## 18. Métricas de Éxito del Módulo

Se considerará exitoso si:

- los estudiantes logran completar los tres niveles de práctica;
- pueden explicar el pipeline de ML aplicado a materiales;
- obtienen modelos con desempeño cuantificable y razonable;
- comprenden la diferencia entre datos crudos, features y variables objetivo;
- pueden usar al menos una base de datos de materiales vía API o dataset estructurado.

---

## 19. Hoja de Ruta de Implementación

### Fase 1. Diseño
- formalización del temario;
- definición de datasets;
- selección de ejemplos.

### Fase 2. Desarrollo
- creación de notebooks por unidad;
- desarrollo de prácticas escalonadas;
- pruebas de ejecución.

### Fase 3. Validación
- revisión técnica del código;
- revisión pedagógica;
- ajuste de tiempos y dificultad.

### Fase 4. Despliegue Académico
- integración al curso o diplomado;
- entrega de materiales;
- aplicación piloto.

---

## 20. Conclusión

El Módulo 4.1 representa una pieza estratégica para vincular la ciencia de materiales con metodologías modernas de machine learning. Su diseño está orientado a formar competencias aplicadas y transferibles, con un enfoque gradual que combina fundamentos, herramientas, datos reales y práctica reproducible.

La propuesta permite sentar bases sólidas para cursos más avanzados en informática de materiales, descubrimiento acelerado de materiales y aprendizaje automático científico.
