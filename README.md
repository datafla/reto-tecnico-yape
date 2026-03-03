# Desafío Técnico Senior – Business Intelligence & Analytics (Yape)

Este repositorio contiene la resolución del Desafío Técnico para el rol de **Analista de Datos Senior / BI** en la industria FinTech. El objetivo es realizar un análisis estratégico rápido, validación técnica y análisis exploratorio de datos de una plataforma financiera.

## Tabla de Contenidos
- [Descripción del Proyecto](#descripción-del-proyecto)
- [Estructura del Repositorio](#estructura-del-repositorio)
- [Definiciones Estratégicas](#definiciones-estratégicas)
- [Tecnologías Utilizadas](#tecnologías-utilizadas)
- [Instalación y Uso](#instalación-y-uso)

## Descripción del Proyecto
El proyecto aborda un caso de negocio donde se busca identificar decisiones críticas basadas en datos de usuarios, proponer métricas clave (como Churn y CLV) y realizar un análisis técnico sobre un dataset de usuarios de una Fintech.

El análisis se divide en:
1. **Marco Estratégico:** Identificación de decisiones críticas y métricas de negocio.
2. **Definiciones y Métricas:** Propuesta de lógica para Churn y Customer Lifetime Value (CLV).
3. **Validación Técnica:** Procesamiento de datos con Python/Pandas.
4. **Análisis Exploratorio:** Distribuciones, segmentación y análisis de riesgo.

## Estructura del Repositorio
- `reto tecnico_yape.ipynb`: Jupyter Notebook con todo el análisis y código.
- `fintech_users_dataset_senior.csv`: Dataset utilizado para el análisis.
- `Resumen Ejecutivo - reto yape.pptx`: Presentación con los hallazgos principales.
- `Evaluacion Teìcnica Analista Data Senior_V2 - Yape Bo.pdf`: Documento de instrucciones original del reto.

## Definiciones Estratégicas
En el notebook se proponen definiciones personalizadas basadas en el comportamiento de los segmentos de clientes:
- **Churn:** Definido por el tiempo de inactividad (>7 a 20 días según segmento) y actividad transaccional mínima.
- **CLV:** Puntuación ordinal (1-5) basada en ingresos, transacciones promedio y frecuencia.

## Tecnologías Utilizadas
- **Lenguaje:** Python 3.11
- **Librerías:** 
  - `pandas`: Manipulación y análisis de datos.
  - `matplotlib`: Visualización de datos (incluida en el notebook).

## Instalación y Uso
1. Clonar este repositorio.
2. Asegurarse de tener instalado Python y Jupyter Notebook o JupyterLab.
3. Instalar las dependencias necesarias:
   ```bash
   pip install pandas matplotlib
   ```
4. ejecutar el notebook `reto tecnico_yape.ipynb`.
