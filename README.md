# 🗳️ prediccion-elecciones-generales-2027: Arquitectura Híbrida de Inferencia Estadística e Ingesta Tri-Fuente (Python & R)



> **Core Stack:** Python (FastAPI, Statsmodels) & R (Tidyverse, Ggplot2)  
> **Metodología:** Inferencia Estadística Clásica y Fusión de Datos Tri-Fuente (CIS, UV, Google Trends)  
> **Estado del Repositorio:** Fase I (Infraestructura e Ingesta)  

---

## 📋 Visión General del Proyecto
De acuerdo con los plazos constitucionales españoles, las próximas **Elecciones Generales se celebrarán a mediados de 2027**. Este repositorio no es un ejercicio académico redundante; es un **motor analítico de nivel de producción** diseñado para mitigar los sesgos endémicos de las encuestas tradicionales mediante la fusión de tres fuentes de datos heterogéneas y la aplicación de inferencia estadística clásica rigurosa.

El sistema implementa una **arquitectura híbrida desacoplada**: **Python** actúa como el núcleo de ingeniería de datos, automatización de tuberías (ETL) y exposición de microservicios (API REST), mientras que **R** explota el motor analítico, ejecuta la validación formal de hipótesis estadísticas y renderiza visualizaciones optimizadas para la toma de decisiones estratégicas.

---

## 🏗️ Arquitectura de Datos Tri-Fuente (Fusión de Datos)

Para eliminar el sesgo de selección y la "cocina" arbitraria, el sistema unifica mediante claves geoespaciales e ideológicas tres orígenes de datos:
1.  **Microdatos Individuales (CIS):** Matrices en formato SPSS (`.sav`) que contienen vectores de características individuales (edad, género, nivel de estudios, autoubicación ideológica, recuerdo de voto e intención directa).
2.  **Histórico Electoral Estructural (Archivo SEA - Universidad de Valencia):** Series temporales desde 1977 desglosadas a nivel provincial que actúan como *prior* de comportamiento electoral y abstención estructural.
3.  **Señales de Atención en Tiempo Real (Google Trends API):** Captura del volumen de búsquedas relativas de líderes y formaciones como proxy de movilización latente y *shocks* de opinión de última hora.

---

## 📁 Estructura del Repositorio de Producción

El proyecto sigue estándares estrictos de diseño de software analítico:

```text
├── data/
│   ├── raw/               # Microdatos crudos (CIS .sav, UV de-facto, logs de API Trends)
│   └── processed/         # Dataframe unificado, normalizado y anonimizado (Formato Parquet)
├── python_version/
│   ├── app/
│   │   ├── __init__.py
│   │   └── main.py        # Microservicio de exposición de predicciones (FastAPI)
│   ├── fase1_ztest.py     # Motor paramétrico de evaluación de volatilidad (statsmodels)
│   ├── fase2_chi2.py      # Analizador de independencia y segmentación categórica (scipy)
│   └── fase3_errors.py    # Modelado analítico del riesgo muestral regional
├── r_version/
│   ├── fase1_ztest.R      # Verificación del contraste de proporciones (stats)
│   ├── fase2_chi2.R       # Explotación de contingencia multivariante (vcd)
│   └── fase3_errors.R     # Pipeline gráfico de densidad de incertidumbre (ggplot2)
└── README.md              # Whitepaper técnico y especificaciones
```

---

## 🚀 Motores Inferenciales y Rigor Matemático

### 📊 FASE 1: Monitoreo de Volatilidad y Análisis de Impacto ("Efecto Campaña")
*   **Caso de Uso de Negocio:** Equivalente a un **A/B Testing** corporativo de gran escala. Valida si las variaciones de intención de voto mensuales están correlacionadas estadísticamente con los picos de atención de Google Trends o si entran dentro del margen de error aleatorio.
*   **Implementación:** Contraste paramétrico bilateral basado en el **Z-test para la diferencia de dos proporciones independientes** ($p_1$ y $p_2$).
*   **Formulación:**
    $$H_0: p_1 = p_2 \quad \text{vs} \quad H_1: p_1 \neq p_2$$
*   **Convergencia Tecnológica:** Para demostrar robustez, el script de Python calcula el estadístico $Z$ mientras que R ejecuta la prueba equivalente mediante el estadístico Chi-cuadrado ($\chi^2$). El sistema valida en tiempo de ejecución que $\chi^2 = Z^2$, garantizando la identidad de los *p-valores*.

### 🔍 FASE 2: Estratificación Dinámica de la Abstención
*   **Caso de Uso de Negocio:** Replicación exacta de los modelos industriales de **Churn / Retención de Usuarios**. Aísla qué combinaciones de variables demográficas aumentan significativamente la probabilidad de desmovilización.
*   **Implementación:** **Test de Independencia de Chi-cuadrado de Pearson ($\chi^2$)** sobre tablas de contingencia $r \times c$, corregido y evaluado mediante la **V de Cramer** para cuantificar el tamaño del efecto real.
*   **Formulación:**
    $$\chi^2 = \sum_{i=1}^{r} \sum_{j=1}^{c} \frac{(O_{ij} - E_{ij})^2}{E_{ij}}$$

### 📉 FASE 3: Cuantificación Analítica del Riesgo Provincial
*   **Caso de Uso de Negocio:** Gestión del riesgo analítico en la toma de decisiones geolocalizadas. España asigna sus escaños en 52 circunscripciones independientes bajo la Ley D'Hondt. Este módulo dinamita el mito del "margen de error único" demostrando cómo la incertidumbre se expande exponencialmente en submuestras pequeñas.
*   **Implementación:** Intervalos de Confianza (IC) al 95% para proporciones poblacionales calculados bajo las condiciones del Teorema del Límite Central:
    $$IC = \hat{p} \pm Z_{\alpha/2} \times \sqrt{\frac{\hat{p}(1-\hat{p})}{n}}$$
*   **Output Gráfico:** El sistema genera gráficos de barras de error (*Error Bars*) asimétricos ordenados por densidad muestral ($n$), acotando el intervalo de confianza real por provincia para alertar al modelo predictivo de dónde se requiere mayor suavizado (*smoothing*).

---

## 🔌 Arquitectura de Consumo: API REST Corporativa (FastAPI)

El backend de Python expone una capa de servicios asíncrona lista para ser integrada en plataformas de visualización de datos o consumida por clientes de terceros mediante JSON estructurado:

*   `GET /api/v1/nowcasting/national`: Retorna el porcentaje ponderado de voto estimado a nivel nacional procesando la fusión tri-fuente.
*   `GET /api/v1/nowcasting/provincial/{codigo_ine}`: Expone el vector de estimación específico por circunscripción junto con los límites estadísticos de error calculados en la *Fase 3*.
*   `GET /api/v1/analytics/volatility-index`: Entrega la matriz de coeficientes de los *Z-tests* mensuales, permitiendo monitorizar si el mercado político está en un estado de estabilidad o de alta volatilidad.

---

## 📈 Roadmap Técnico hacia las Elecciones de 2027

Este repositorio representa la **Fase I (Infraestructura de Inferencia y Homogeneización)** de un ecosistema predictivo incremental:

1.  **Fase I (Actual):** Ingesta híbrida tri-fuente, limpieza de nulos y modelado clásico del error muestral.
2.  **Fase II (Próximo Módulo):** Implementación de Modelos de Elección Discreta (**Regresión Logística Multinomial**) para calcular vectores de probabilidad de voto a nivel de individuo.
3.  **Fase III (Despliegue Predictivo):** Construcción del modelo de **Regresión Multinivel y Post-estratificación (MRP)** combinando las probabilidades individuales con el censo del INE y simulando el reparto de escaños por provincia (Ley D'Hondt).
4.  **Fase IV (Producción):** Automatización de tareas mensuales con Prefect/Airflow y despliegue del Dashboard interactivo final en tiempo real.

---
*Desarrollado y mantenido de forma independiente como proyecto insignia de Portafolio en Big Data y Ciencia de Datos.*
