# ConnectaTel-Analysis

# 📊 Análisis de clientes y patrones de consumo – ConnectaTel

## 📌 Descripción del proyecto

Este proyecto consiste en un análisis exploratorio de datos (EDA) de ConnectaTel, una empresa de telecomunicaciones, con el propósito de comprender el comportamiento de sus clientes y sus patrones de consumo en los servicios de llamadas y mensajería.

A través de la exploración, limpieza, transformación y visualización de los datos, se busca identificar segmentos de clientes según su edad y nivel de uso, detectar oportunidades comerciales y formular recomendaciones que contribuyan a mejorar las estrategias de fidelización, captación y generación de ingresos.

## 🎯 Objetivo del proyecto

Analizar el comportamiento de los clientes de ConnectaTel durante el primer semestre de 2024, identificando patrones de consumo en los servicios de llamadas y mensajería, así como diferencias entre grupos de edad y niveles de uso.

A partir de los resultados, se pretende identificar segmentos relevantes para el negocio y proponer estrategias comerciales orientadas a fortalecer la relación con los clientes y optimizar la oferta de servicios.

## 📂 Datasets utilizados

Para el desarrollo del análisis se utilizaron dos conjuntos de datos:

| Dataset | Descripción |
|---|---|
| `Users` | Contiene información de los clientes, como identificador, edad, ciudad, plan contratado y fecha de registro o cancelación. |
| `Usage` | Contiene información relacionada con el consumo de los servicios, incluyendo fechas, tipo de actividad, duración de llamadas y longitud de mensajes. |
| `Plans` | Información de los planes actuales precio, minutos incluidos, GB incluidos, costo por extra.

**Periodo de análisis:** del 1 de enero al 30 de junio de 2024.

## ⚙️ Etapas del análisis

El proyecto se desarrolló mediante las siguientes etapas:

### 1. Exploración inicial de los datos
- Carga e inspección de los datasets.
- Revisión de dimensiones, tipos de datos y estructura de las columnas.
- Identificación de valores únicos, registros duplicados y estadísticas descriptivas.
- Análisis de la calidad y consistencia de la información.

### 2. Limpieza y preparación de los datos
- Identificación y tratamiento de valores faltantes.
- Detección y tratamiento de valores sentinels, como `-999` en la columna `age` y `?` en `city`.
- Conversión y validación de formatos de fecha.
- Identificación de registros fuera del periodo de análisis.
- Evaluación de los valores nulos en `duration` y `length` según el tipo de registro.
- Conservación de los valores atípicos que representan comportamientos reales de consumo.

### 3. Análisis exploratorio de datos (EDA)
- Análisis de la distribución de edades de los clientes.
- Exploración de la frecuencia de uso de los servicios de llamadas y mensajería.
- Identificación de patrones de consumo mediante histogramas y otras visualizaciones.
- Detección y evaluación de valores atípicos (*outliers*).
- Análisis de las variables relacionadas con la cantidad de llamadas, minutos de conversación y mensajes enviados.

### 4. Segmentación de clientes
Se realizó una segmentación considerando dos dimensiones principales:

- **Grupo de edad:** jóvenes, adultos y adultos mayores.
- **Nivel de uso:** bajo, medio y alto.

Se analizaron las combinaciones de ambos criterios para identificar los segmentos más representativos y comprender sus patrones de consumo.

### 5. Identificación de hallazgos y recomendaciones
- Identificación de los segmentos con mayor participación.
- Evaluación de los patrones de consumo por grupo de edad.
- Identificación de oportunidades de fidelización y captación.
- Elaboración de recomendaciones comerciales para ConnectaTel.

## ▶️ Cómo ejecutar el notebook

El análisis se encuentra desarrollado en un notebook de Python (`.ipynb`) y puede ejecutarse utilizando Google Colab.

## ▶ Cómo abrir el notebook en Google Colab

Haz clic en el siguiente botón:

[![Open In Colab](https://colab.research.google.com/drive/18H1a9SC7QekPwccpjuDXeE5tRgAvruOj#scrollTo=86ec0f08)](https://github.com/Adriana-Alejandra-Taborda-Ramirez/Analysis-ConnectaTel/blob/main/Project_ConnectaTel.ipynb)

### Librerías utilizadas

El análisis se desarrolla en Python y utiliza herramientas para la manipulación, limpieza y análisis de datos, entre ellas:

- `Pandas`: exploración, manipulación y limpieza de datos.
- `NumPy`: operaciones numéricas y tratamiento de valores.
- `Matplotlib`: creación de visualizaciones.
- `Seaborn`: visualización y exploración de distribuciones estadísticas.

## 🔄 Guía de reproducción

Para reproducir el análisis desde cero, sigue estos pasos:

1. **Obtener los datos:** disponer de los datasets originales `Users`, `Usage` y ´plans´.
2. **Cargar los archivos:** importar los conjuntos de datos en el entorno de Python.
3. **Explorar la información:** revisar la estructura, dimensiones, tipos de datos y calidad de los registros.
4. **Preparar los datos:** aplicar los tratamientos de valores faltantes, centinelas, fechas y demás inconsistencias identificadas.
5. **Realizar el EDA:** ejecutar los análisis estadísticos y las visualizaciones para comprender los patrones de consumo.
6. **Segmentar los clientes:** clasificar los registros según los grupos de edad y niveles de uso definidos en el proyecto.
7. **Interpretar los resultados:** revisar los hallazgos, identificar oportunidades comerciales y formular recomendaciones.

Es importante ejecutar las celdas en el orden establecido para garantizar que las transformaciones y variables necesarias estén disponibles durante todo el análisis.

## 💡 Principales hallazgos

Entre los resultados más relevantes se identificaron:

- El nivel de uso medio concentra aproximadamente el 73,59 % de los clientes.
- Los adultos representan el grupo etario más numeroso de la base analizada.
- El segmento de adultos con uso medio es el más representativo, con un 37,51 % del total de clientes.
- Los adultos mayores con uso medio representan el 22,28 %.
- Se identificaron valores atípicos en las variables relacionadas con la cantidad de mensajes, llamadas y minutos de conversación, que se conservaron por representar posibles patrones reales de consumo.

## 🛠️ Herramientas y tecnologías

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Jupyter Notebook

## 📈 Resultado del proyecto

Como resultado, se desarrolló un análisis exploratorio y una segmentación de clientes que permiten comprender mejor los patrones de consumo de ConnectaTel.

Los hallazgos proporcionan información para orientar estrategias de fidelización, incentivar el uso de los servicios, explorar oportunidades de captación de clientes y evaluar posibles mejoras en la oferta comercial.

---

**Proyecto de análisis de datos – ConnectaTel**  
*Data Analytics | Python | EDA | Data Cleaning | Customer Segmentation*
