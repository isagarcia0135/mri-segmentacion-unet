# 🧠 Segmentación de regiones tumorales en MRI con U-Net

Red **U-Net** que segmenta las regiones tumorales anotadas en resonancias magnéticas cerebrales, con una aplicación interactiva que muestra la imagen original, la máscara predicha y una superposición.

> ⚠️ **Proyecto educativo, no diagnóstico.** No debe usarse para tomar decisiones clínicas.

## 🎯 Objetivo

Entrenar una U-Net que segmente las regiones definidas en las anotaciones del dataset y analizar dónde acierta y dónde falla: lesiones pequeñas, bordes poco definidos y variaciones de brillo y contraste.

## 📦 Dataset

[LGG MRI Segmentation](https://www.kaggle.com/datasets/mateuszbuda/lgg-mri-segmentation) (Kaggle): 3.929 cortes de resonancia de **110 pacientes**. Cada imagen mide 256×256 px con 3 canales (pre-contraste, FLAIR y post-contraste), junto con su máscara binaria.

## 🔄 Pipeline

1. **Partición por paciente** (70 / 15 / 15): 77 pacientes de entrenamiento, 16 de validación y 17 de prueba (2.714 / 615 / 600 cortes). Se reparten pacientes completos para que cortes del mismo paciente no queden en conjuntos distintos.
2. **Aumento de datos** con transformaciones geométricas idénticas en imagen y máscara. La prueba de consistencia da un IoU medio de 0.997.
3. **Arquitectura U-Net** con codificador, cuello de botella, decodificador y conexiones de salto: 7.77 M de parámetros, base de 32 filtros.
4. **Entrenamiento** con pérdida basada en Dice, métricas Dice e IoU, callbacks (EarlyStopping y guardado del mejor modelo). Mejor época: 53 de 60.
5. **Evaluación** en prueba, análisis de errores por paciente, tamaño de lesión y contraste.
6. **Aplicación interactiva** con umbral de segmentación ajustable.

## 📊 Resultados (conjunto de prueba, 600 cortes)

| Métrica | Dice | IoU |
|---------|------|-----|
| Global | 0.755 | 0.606 |
| Media por corte (215 cortes con región) | 0.701 | 0.606 |
| Mediana por corte | 0.824 | — |
| Media por paciente (17) | 0.709 ± 0.206 | 0.615 ± 0.192 |

**Hallazgos**
- Cerca del **72 %** de los cortes con región anotada se segmentó correctamente; 17 % de forma parcial y 12 % se omitió.
- Los errores se concentran en pocos pacientes: uno solo explica 16 de las 25 regiones omitidas y 14 de los 35 falsos positivos.
- El desempeño baja en **lesiones pequeñas** (Dice medio 0.582 frente a 0.786 en las grandes).
- Los bordes difusos se asocian a menor Dice. Oscurecer o bajar el contraste artificialmente también lo reduce.
- Las probabilidades del modelo están saturadas (casi 0 o 1), por lo que mover el umbral cambia poco el área segmentada.

## 🛠️ Tecnologías

Python · TensorFlow / Keras · NumPy · Albumentations · Matplotlib · Google Colab

## ▶️ Cómo ejecutar

1. Abre `notebooks/mri_unet.ipynb` en [Google Colab](https://colab.research.google.com/) y activa una GPU (`Runtime → Change runtime type`).
2. Ejecuta las celdas en orden. El dataset se descarga con `kagglehub`.
3. Monta tu Google Drive cuando se te pida: ahí se guarda el mejor modelo.

## 👥 Autores

- Ana María Vélez Ramírez
- Juan José Galvis Copete
- Isabella García Gómez

**Universidad del Quindío** · Ingeniería de Sistemas
