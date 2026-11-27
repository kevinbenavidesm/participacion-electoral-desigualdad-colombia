# participacion-electoral-desigualdad-colombia
Análisis cuantitativo de la relación entre condiciones socioeconómicas, criminalidad y comportamiento electoral en los municipios colombianos (2022), mediante correlación de Pearson, regresión lineal múltiple y regresión logística.
# Participación Electoral y Condiciones Estructurales en los Municipios Colombianos (2022)

**Investigación cuantitativa | Ciencia Política | Universidad de Antioquia**

## Descripción del proyecto

Esta investigación analiza la relación entre las condiciones socioeconómicas, la criminalidad y la participación electoral en los municipios colombianos durante las elecciones presidenciales de 2022.

Mediante la integración de bases de datos de fuentes institucionales, se construyó un conjunto de información municipal para examinar cómo las condiciones estructurales de los territorios se relacionan con el comportamiento electoral y la capacidad de movilización ciudadana.

El proyecto combina estadística descriptiva, análisis de correlación y modelos de regresión para identificar patrones, explorar relaciones entre variables y evaluar la capacidad predictiva de las condiciones socioeconómicas y territoriales.

## Pregunta de investigación

¿Qué papel juegan las privaciones socioeconómicas y la criminalidad en la configuración de la participación electoral municipal en Colombia durante las elecciones presidenciales de 2022, y en qué medida el perfil estructural de un municipio permite predecir si su ciudadanía supera el umbral de movilización democrática mínima?

## Objetivo

Analizar la relación entre las condiciones socioeconómicas, la criminalidad y la movilización electoral municipal en Colombia, mediante herramientas estadísticas y modelos predictivos que permitan identificar patrones territoriales y evaluar la capacidad explicativa de diferentes variables estructurales.

## Fuentes de información

La investigación integra información procedente de tres fuentes institucionales:

- **Registraduría Nacional del Estado Civil:** formulario E-11 de la primera vuelta presidencial del 29 de mayo de 2022, con información electoral desagregada por puesto de votación, edad y sexo.
- **Policía Nacional de Colombia:** registros de hurtos a residencias y establecimientos comerciales, filtrados para el año 2022.
- **TerriData - Departamento Nacional de Planeación (DNP):** indicadores municipales de Necesidades Básicas Insatisfechas (NBI), Índice de Pobreza Multidimensional (IPM), analfabetismo y cobertura educativa.

El conjunto de análisis integra 1.121 municipios colombianos y 21 variables.

## Metodología y técnicas estadísticas

El desarrollo de la investigación comprende tres procedimientos cuantitativos principales:

### 1. Correlación de Pearson

Se examinó la relación entre las Necesidades Básicas Insatisfechas (NBI) y el volumen de votantes municipales, con el propósito de identificar la dirección y fuerza de su asociación lineal.

Resultado reportado: r = -0.1798.

### 2. Regresión lineal múltiple

Se construyó un modelo de regresión lineal múltiple para analizar la relación entre el volumen de votantes y diferentes características socioeconómicas, demográficas y territoriales.

Entre las variables explicativas se incluyeron:

- Necesidades Básicas Insatisfechas (NBI).
- Índice de Pobreza Multidimensional (IPM).
- Tasa de analfabetismo.
- Criminalidad, mediante transformación logarítmica de los hurtos.
- Proporción de votantes jóvenes.
- Proporción de mujeres votantes.
- Infraestructura electoral, aproximada mediante el número de puestos de votación.

Resultado reportado: R² = 0.7500 en el conjunto de prueba.

### 3. Regresión logística binaria

Se desarrolló un modelo de clasificación para identificar municipios con niveles altos o bajos de movilización electoral.

La variable dependiente se construyó a partir de un umbral correspondiente a la mediana nacional del volumen de votantes: 5.182.

Resultado reportado: Accuracy de 77.78%.

## Análisis exploratorio y visualización de datos

Se desarrollaron diferentes visualizaciones para explorar la distribución de las variables, identificar patrones territoriales y facilitar la interpretación de los resultados estadísticos.

Entre las representaciones gráficas elaboradas se encuentran:

- **Histogramas:** exploración de la distribución del volumen de votantes y de los indicadores socioeconómicos.
- **Diagramas de dispersión:** análisis visual de la relación entre pobreza estructural y volumen de votantes.
- **Gráficos de correlación:** identificación de asociaciones entre variables cuantitativas.
- **Gráficos de valores reales frente a predichos:** evaluación visual del ajuste del modelo de regresión lineal.
- **Gráficos de coeficientes estandarizados:** comparación de la dirección y magnitud de las variables explicativas.
- **Matrices de confusión:** evaluación del desempeño de la clasificación logística.
- **Gráficos de coeficientes logísticos:** representación de la relación entre las variables independientes y la probabilidad de clasificación electoral.

Las visualizaciones se desarrollaron mediante Matplotlib y Seaborn, integradas en el entorno de Jupyter Notebook.

## Resultados principales

Los tres procedimientos estadísticos permitieron identificar diferentes aspectos de la relación entre las condiciones estructurales y el comportamiento electoral municipal.

Entre los resultados reportados destacan:

- La correlación entre NBI y el logaritmo del volumen de votantes fue negativa y débil (r = -0.1798).
- El modelo de regresión lineal múltiple alcanzó un R² de 0.7500 en el conjunto de prueba.
- El número de puestos de votación presentó una importante capacidad explicativa dentro del modelo lineal.
- Las variables NBI e IPM mantuvieron coeficientes negativos en el modelo lineal.
- El modelo de regresión logística obtuvo una precisión global del 77.78%.
- La matriz de confusión permitió evaluar los aciertos y errores de clasificación para municipios con niveles altos y bajos de movilización electoral.

## Interpretación desde la Ciencia Política

Los resultados permiten reflexionar sobre las desigualdades territoriales y sus posibles implicaciones para el ejercicio de la participación democrática en Colombia.

La investigación plantea que las diferencias en el comportamiento electoral municipal no deben interpretarse exclusivamente desde las preferencias individuales o el interés ciudadano. También es necesario considerar las condiciones materiales, educativas, institucionales y territoriales que pueden facilitar o limitar el ejercicio del derecho al voto.

Asimismo, el análisis evidencia la importancia de incorporar variables estructurales y de infraestructura electoral para comprender las diferencias en el volumen de votantes entre municipios.

## Herramientas y tecnologías

- Python.
- Pandas y NumPy.
- Matplotlib y Seaborn.
- Scikit-learn.
- Jupyter Notebook.
- Estadística descriptiva e inferencial.
- Correlación de Pearson.
- Regresión lineal múltiple.
- Regresión logística binaria.
- Análisis exploratorio de datos (EDA).
- Visualización de datos.

## Estructura del repositorio

- `1000065824_Kevin_Benavides_Molina_trabajofinal.ipynb`: notebook principal con el desarrollo metodológico, procesamiento de datos, análisis estadístico, visualizaciones y modelos predictivos.
- `dataset_final.csv`: conjunto de datos municipal utilizado en los análisis.
- `Anexo 2.xlsx`: archivo complementario de información.
- `TerriData_Dim14.xlsx`: indicadores territoriales relacionados con pobreza.
- `TerriData_Dim4.xlsx`: indicadores territoriales relacionados con educación.

## Limitaciones

Los resultados representan asociaciones estadísticas y capacidades predictivas, no relaciones causales demostradas. Además, el volumen absoluto de votantes no equivale a una tasa de participación electoral, por lo que las diferencias poblacionales y de infraestructura municipal deben considerarse al interpretar los resultados.

La clasificación logística utiliza la mediana del volumen de votantes como umbral, por lo que identifica municipios con volúmenes relativamente altos o bajos y no mide directamente la proporción de ciudadanos habilitados que acudieron a votar.

## Autor

**Kevin Santiago Benavides Molina**

Estudiante de Ciencia Política  
Facultad de Derecho y Ciencias Políticas  
Universidad de Antioquia

**Curso:** Diseños Cuantitativos en Ciencias Políticas  
**Periodo académico:** 2026-1  
**Docente:** Alejandro Henao

---

*Proyecto académico de investigación cuantitativa orientado al análisis estadístico de fenómenos políticos y sociales mediante herramientas computacionales.*
