# gold-recovery-prediction

## Descripción del Proyecto
Este proyecto se desarrolla en el contexto de la minería del oro. La empresa Zyfra busca optimizar sus procesos industriales mediante el uso de Machine Learning.

El objetivo es construir un modelo capaz de predecir la cantidad de oro recuperado en diferentes etapas del proceso de extracción, con el fin de mejorar la eficiencia y reducir parámetros no rentables.

---

## Objetivo

Predecir dos variables clave del proceso:

- rougher.output.recovery: recuperación después de la flotación
- final.output.recovery: recuperación final después de la purificación

Evaluación mediante la métrica:
- sMAPE (Symmetric Mean Absolute Percentage Error)

Métrica final:
- Combinación de ambas predicciones (rougher y final)

---

## Proceso Industrial

### 1. Flotación (Rougher)
- Se procesa el mineral para obtener un concentrado inicial
- Se generan colas (residuos con bajo contenido de oro)
- Variables relevantes:
  - Volumen de aire
  - Tamaño de partículas
  - Reactivos químicos

### 2. Purificación
- El concentrado rougher pasa por dos etapas de limpieza
- Se obtiene el concentrado final
- Se eliminan impurezas adicionales

---

## Dataset

Archivos disponibles:

- gold_recovery_train.csv
- gold_recovery_test.csv
- gold_recovery_full.csv

Características:
- Datos indexados por fecha y hora
- Variables organizadas como:
  - [stage].[parameter_type].[parameter_name]

Ejemplo:
- rougher.input.feed_ag

Importante:
- El conjunto de prueba no contiene variables objetivo
- Algunas variables del entrenamiento no están disponibles en test
- El dataset full contiene toda la información, pero incluye valores faltantes

---

## Metodología

### 1. Preparación de datos
- Verificación de valores nulos
- Análisis de consistencia
- Alineación de columnas entre train y test
- Eliminación de variables no disponibles en test

---

### 2. Análisis Exploratorio
- Distribución de concentraciones de oro
- Evaluación de estabilidad del proceso
- Identificación de outliers

---

### 3. Cálculo de recuperación
Se validó la fórmula de recuperación para asegurar la consistencia de los datos.

---

### 4. Modelado

Modelo principal:
- XGBoost Regressor

Se entrenaron modelos independientes para:
- Rougher recovery
- Final recovery

---

## Resultados

### Recuperación FINAL
- sMAPE CV: 7.42%

### Recuperación ROUGHER
- sMAPE CV: 8.18%

### Métrica combinada
- sMAPE Final: 7.61%

Interpretación:
- sMAPE < 10% se considera excelente en entornos industriales
- Ambos modelos cumplen este criterio

---

## Análisis de Resultados

### Desempeño del modelo
- Alta precisión en ambas etapas
- Mejor desempeño en la etapa final
- Configuraciones similares sugieren estabilidad del modelo

---

### Mejor modelo: XGBoost

Configuración:

- Final:
  - n_estimators = 130
  - max_depth = 19

- Rougher:
  - n_estimators = 130
  - max_depth = 17

Ventajas:
- Captura relaciones no lineales complejas
- Buen rendimiento en procesos industriales
- Alta capacidad predictiva

---

## Limitaciones

### Dataset shift
- Diferencias entre datos de entrenamiento y prueba
- Cambios en condiciones operativas reales

### Datos faltantes
- Targets incompletos en dataset full:
  - final.output.recovery: 5242 / 5856
  - rougher.output.recovery: 5026 / 5856

### Evaluación en test
- El conjunto de prueba no contiene targets
- No es posible evaluar métricas reales en test
- Uso de dataset full para evaluación puede introducir errores

---

## Conclusiones

- El modelo logra un rendimiento sobresaliente en validación cruzada
- XGBoost demuestra ser adecuado para problemas industriales complejos
- Existe un gap entre validación y condiciones reales (dataset shift)
- En producción, el modelo genera predicciones sin conocer el valor real

---
