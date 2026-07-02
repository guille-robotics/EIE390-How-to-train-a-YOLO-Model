"""# 👁️ EIE 390: Robótica e Inteligencia Artificial — Detección de Objetos con YOLO

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![YOLO](https://img.shields.io/badge/YOLO-Ultralytics-yellow)](https://ultralytics.com/)
[![Google Colab](https://img.shields.io/badge/Colab-GPU_T4-orange?logo=googlecolab&logoColor=white)](https://colab.research.google.com/)
[![Roboflow](https://img.shields.io/badge/Dataset-Roboflow-purple)](https://roboflow.com/)
[![PUCV](https://img.shields.io/badge/Universidad-PUCV--EIE-blue)](https://www.pucv.cl/)

¡Bienvenido al módulo de **Visión Artificial y Detección de Objetos**! En este repositorio exploraremos la arquitectura **YOLO (You Only Look Once)**, el estándar actual en la industria para la detección de objetos en tiempo real. 

El material está diseñado para enseñar el flujo de trabajo completo (Pipeline) de MLOps en visión computacional: desde la recopilación y curación de datos hasta el entrenamiento de redes neuronales convolucionales en entornos acelerados por GPU.

---

## 📂 Contenido del Repositorio

Este repositorio contiene material teórico y práctico enfocado en aplicaciones reales:

### 📓 Cuadernos de Laboratorio
* **`EIE_390_Detección_de_Objetos_con_YOLO.ipynb`**: Cuaderno central del laboratorio. Guía paso a paso en **Google Colab** para:
  * Conectarse a una GPU para aceleración de IA.
  * Importar datasets curados y etiquetados directamente desde **Roboflow**.
  * Entrenar modelos de la familia YOLO.
  * Realizar inferencias y predicciones en imágenes de validación.

### 📚 Material de Clases (Presentaciones PDF)
* **`Clase 1.2 - Yolo.pdf`**: Presentación sobre los fundamentos de YOLO, la importancia de la calidad y equilibrio de los datos de entrenamiento, y cómo construir, etiquetar y exportar un dataset utilizando la plataforma Roboflow.
* **`Metricas_de_Evaluacion___YOLO.pdf`**: Guía indispensable sobre cómo evaluar un modelo de IA objetivamente, diferenciando clasificación de detección. Abarca conceptos clave como:
  * *Precision, Recall y F1-score.*
  * *IoU (Intersection over Union).*
  * *mAP50 y mAP50-95 (Mean Average Precision).*
  * *Matrices de Confusión.*

---

## ⚙️ Flujo de Trabajo (Pipeline)

```text
┌────────────────┐      ┌─────────────────┐      ┌────────────────┐
│  1. Datos      │      │ 2. Entrenamiento│      │ 3. Inferencia  │
│  (Roboflow)    ├─────>│   (Google Colab)├─────>│  (YOLO Model)  │
│  Etiquetado    │      │   GPU Acelerada │      │  Predicciones  │
└────────────────┘      └─────────────────┘      └────────────────┘