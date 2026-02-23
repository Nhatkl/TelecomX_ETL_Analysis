# TelecomX - Análisis ETL de Clientes

## Descripción del Proyecto

Este proyecto realiza un proceso completo de ETL (Extract, Transform, Load) sobre los datos de clientes de TelecomX, una empresa de telecomunicaciones. El objetivo principal es transformar datos crudos en un formato estructurado y limpio que permita realizar análisis profundos sobre el comportamiento de los clientes y predecir la deserción (churn).

Los datos originales están en formato JSON anidado, lo que representa un desafío común en la industria: trabajar con APIs que devuelven estructuras complejas. A través de este proceso ETL, convertimos estos datos en un DataFrame plano y enriquecido, listo para análisis y visualizaciones.

## Propósito del Análisis

El propósito de este análisis es:

- Extraer datos desde una API (simulada con archivo JSON)
- Transformar y aplanar estructuras anidadas
- Limpiar datos y manejar valores especiales
- Crear nuevas variables que aporten valor analítico
- Cargar los datos procesados en múltiples formatos
- Analizar patrones de churn y comportamiento de clientes

## Estructura del Proyecto
TelecomX_ETL/
│
├── TelecomX_ETL_Analysis.ipynb # Notebook principal con todo el proceso ETL
├── README.md # Documentación del proyecto
├── TelecomX_Data.json # Datos originales (fuente)
│
├── data/ # Datos generados (después del ETL)
│ ├── telecomx_procesado.csv
│ ├── telecomx_procesado.xlsx
│ └── telecomx_procesado.json
│
└── images/ # Imágenes para el README
├── churn_distribution.png
├── churn_by_tenure.png
└── services_by_churn.png


## Tecnologías Utilizadas

- Python 3.8+
- Pandas - Manipulación y transformación de datos
- NumPy - Operaciones numéricas
- Matplotlib - Visualización de datos
- Seaborn - Visualización estadística
- JSON - Procesamiento de datos anidados
- Google Colab - Entorno de desarrollo

## Proceso ETL Detallado

### Extracción

Los datos se extraen de un archivo JSON que contiene información anidada de clientes. Cada registro tiene la siguiente estructura:

```json
{
  "customerID": "0002-ORFBO",
  "Churn": "No",
  "customer": {
    "gender": "Female",
    "SeniorCitizen": 0,
    "Partner": "Yes",
    "Dependents": "Yes",
    "tenure": 9
  },
  "phone": {
    "PhoneService": "Yes",
    "MultipleLines": "No"
  },
  "internet": {
    "InternetService": "DSL",
    "OnlineSecurity": "No",
    "OnlineBackup": "Yes",
    "DeviceProtection": "No",
    "TechSupport": "Yes",
    "StreamingTV": "Yes",
    "StreamingMovies": "No"
  },
  "account": {
    "Contract": "One year",
    "PaperlessBilling": "Yes",
    "PaymentMethod": "Mailed check",
    "Charges": {
      "Monthly": 65.6,
      "Total": "593.3"
    }
  }
}