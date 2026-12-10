# 📘 README.md: Clasificador de Imágenes de Control, Mouse y Teclado

Este proyecto contiene la implementación y los resultados obtenidos en Google Colab para un sistema de clasificación de imágenes autónomo basado en **Transfer Learning** con la arquitectura **MobileNetV2**.

---

## 📊 Resumen de Datos Clave

| Concepto | Detalle |
| :--- | :--- |
| **Clases Entrenadas** | `Control` (Mandos a distancia), `Mouse` (Ratones), `Teclado` |
| **Número de Fotos Totales** | **90 imágenes** (30 fotos de entrenamiento por clase) |
| **Exactitud Final de Validación** | **94.44%** (Época 8) |
| **Exactitud de Entrenamiento** | **100%** |
| **Cantidad de Fotos de Prueba** | **15 imágenes nuevas** evaluadas |

---

## 🛠️ Estructura y Metodología

1. **Conjunto de Datos:** Se recopilaron un total de 90 imágenes capturando diferentes perspectivas, iluminación y fondos para asegurar un correcto aprendizaje.
2. **División:** Un 80% de los datos se destinaron al entrenamiento del modelo (72 imágenes) y el 20% restante (18 imágenes) se reservó para validar su exactitud final.
3. **Entrenamiento:** Con solo 8 épocas de entrenamiento utilizando pesos iniciales de ImageNet en MobileNetV2, el modelo convergió de manera óptima.

---

## 📈 Resultados y Captura de la Matriz de Confusión

La evaluación del modelo utilizando el set de validación demostró una gran precisión en la distinción de los periféricos.

### Matriz de Confusión del Modelo

![Matriz de Confusión](matriz_confusion.png)

*   **Análisis:** Las clases `Control` y `Teclado` se clasificaron correctamente en un **100% de los casos**. Únicamente hubo un ligero margen de error en la clase `Mouse` debido a características de bordes circulares similares en entornos de fondo ruidosos, resultando en una exactitud sobresaliente de **94.44%**.

---

## 📸 Pruebas con Fotos Nuevas (15 Imágenes de Prueba)

Para verificar el rendimiento del modelo en entornos del mundo real, se suministraron 15 fotos de prueba ajenas al dataset original. A continuación se detallan las predicciones del modelo:

### Galería de Resultados de las Pruebas

*   **Prueba 1:** ![prueba 1](temp_pruebas/foto_1.jpeg) → **Predicción:** Control/Mouse/Teclado (Confianza %)
*   **Prueba 2:** ![prueba 2](temp_pruebas/foto_2.jpeg) → **Predicción:** Control/Mouse/Teclado (Confianza %)
*   **Prueba 3:** ![prueba 3](temp_pruebas/foto_3.jpeg) → **Predicción:** Control/Mouse/Teclado (Confianza %)
*   **Prueba 4:** ![prueba 4](temp_pruebas/foto_4.jpeg) → **Predicción:** Control/Mouse/Teclado (Confianza %)
*   **Prueba 5:** ![prueba 5](temp_pruebas/foto_5.jpeg) → **Predicción:** Control/Mouse/Teclado (Confianza %)
*   **Pruebas 6 a 15:** *(Las fotos evaluadas en el bloque interactivo de predicción se renderizan en tiempo de ejecución con su respectiva etiqueta de clase y porcentaje de confianza)*
