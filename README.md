# Telecom X - Parte 2: Predicción de Churn (Evasión de Clientes)

## Descripción del Proyecto
Este proyecto constituye la segunda fase del análisis integral de la base de datos de clientes de la empresa Telecom X. Su objetivo principal es aplicar técnicas avanzadas de Machine Learning para predecir la probabilidad de que un cliente cancele su servicio (Churn). A partir de los resultados cuantitativos y el análisis exploratorio, se proponen estrategias de retención accionables para el negocio.

## Metodología y Flujo de Trabajo
El desarrollo del proyecto se estructuró de manera sistemática para asegurar la viabilidad e integridad de los modelos predictivos:

1. **Extracción y Limpieza:** Carga del conjunto de datos pre-procesado (`TelecomX_limpio.csv`) y exclusión de identificadores únicos carentes de valor predictivo.
2. **Transformación de Variables (Encoding):** Conversión de variables categóricas nominales en formato numérico mediante técnicas de One-Hot Encoding para su correcta interpretación algorítmica.
3. **Análisis de Proporciones y Balanceo de Clases:** Identificación de un agudo desbalance en la variable objetivo (aproximadamente 3:1 a favor de clientes retenidos) y subsecuente aplicación de la técnica SMOTE (Synthetic Minority Over-sampling Technique) para generar muestras sintéticas y balancear las clases.
4. **Análisis Exploratorio de Datos (EDA):** Evaluación de la matriz de correlación e identificación de los atributos de mayor varianza y relación directa frente a la cancelación.
5. **Estandarización de Escalas:** Aplicación de `MinMaxScaler` para igualar la dimensionalidad de variables numéricas requerida por algoritmos sensibles a métricas de distancia.
6. **Modelado Predictivo:** Partición del dataset (80% entrenamiento, 20% prueba) y entrenamiento comparativo entre un modelo paramétrico (Regresión Logística) y uno no paramétrico (Random Forest).
7. **Evaluación de Modelos:** Análisis de rendimiento mediante Accuracy, Precision, Recall, F1-Score y visualización por medio de Matrices de Confusión.

## Resultados Clave
La investigación evidenció que el balanceo de los datos es un paso crítico. Los modelos entrenados sobre el conjunto desbalanceado presentaban una sensibilidad (Recall) deficiente, omitiendo la identificación de clientes propensos a la fuga. 

El modelo ganador resultó ser el **Random Forest entrenado con el conjunto balanceado mediante SMOTE**, el cual logró un equilibrio robusto entre métricas (F1-score: 0.85) y una sensibilidad sobresaliente (Recall: 0.86).

### Principales Factores de Fuga
- **Tiempo de Permanencia:** A mayor antigüedad de contrato, la probabilidad de cancelación desciende de manera exponencial.
- **Servicios Específicos:** La adopción del servicio de Internet mediante Fibra Óptica y el uso de Cheques Electrónicos como método de pago incrementan significativamente las probabilidades de cancelación.
- **Planes a Largo Plazo:** La suscripción a contratos con vigencia de uno o dos años funge como un factor de retención fundamental.
- **Servicios Adicionales:** La contratación de Soporte Técnico y Seguridad Web actúan como retenedores críticos.

## Recomendaciones Estratégicas
En respuesta a los insights obtenidos, se proponen las siguientes iniciativas ejecutivas:
- Establecer incentivos promocionales atractivos para favorecer la transición de contratos mensuales hacia compromisos anuales o bianuales, maximizando así el Life Time Value (LTV) del cliente.
- Realizar una auditoría técnica y exhaustiva sobre el segmento de servicio de Fibra Óptica para detectar vulnerabilidades en la calidad de la conexión o deficiencias en la percepción del valor por parte del cliente.
- Lanzar campañas de fidelización empaquetando servicios críticos como el Soporte Técnico o la Seguridad Online de forma temporal, elevando la barrera de salida del consumidor.

## Tecnologías Utilizadas
- **Lenguaje:** Python
- **Librerías principales:** Pandas, Numpy, Scikit-learn, Imbalanced-learn (SMOTE), Matplotlib, Seaborn
- **Entorno:** Jupyter Notebook