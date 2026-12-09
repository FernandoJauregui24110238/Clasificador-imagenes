# Clasificador-imagenes

# 📘 MANUAL DE USO: Clasificador de Imágenes en Google Colab

Este proyecto implementa un clasificador de imágenes utilizando **Transfer Learning** con la red neuronal preentrenada **MobileNetV2**. Está diseñado para identificar tres clases de objetos: **Control**, **Mouse** y **Teclado**.

---

## 📋 Requisitos Previos

Para ejecutar este proyecto, necesitas un archivo comprimido en formato `.zip` que contenga las carpetas con tus imágenes de entrenamiento organizadas de la siguiente manera:

```
Dateset.zip
└───Control/      <-- (Fotos de controles)
└───Mouse/        <-- (Fotos de mouses)
└───Teclado/      <-- (Fotos de teclados)
```

*Nota: El archivo debe llamarse preferiblemente `Dateset.zip`.*

---

## 🚀 Pasos para Ejecutar el Proyecto en Google Colab

Sigue estos pasos en orden para ejecutar correctamente el programa:

### Paso 1: Subir y Descomprimir el Dataset
1. Ve a la primera celda (`Cargar dataset`).
2. Ejecuta la celda presionando el botón de **Play (Reproducir)**.
3. Se abrirá un botón que dice **"Elegir archivos"**. Haz clic en él y selecciona tu archivo `Dateset.zip` de tu computadora.
4. El script se encargará automáticamente de subirlo y descomprimirlo en el entorno temporal de Colab.

### Paso 2: Cargar las Imágenes en TensorFlow
1. Ejecuta la segunda celda de código.
2. El programa buscará la carpeta descomprimida, creará los lotes de imágenes y los dividirá de forma automática:
   * **80%** de las fotos para entrenamiento.
   * **20%** de las fotos para validar la precisión.
3. Al finalizar, verás en pantalla los nombres de las clases detectadas.

### Paso 3: Construir el Modelo (MobileNetV2)
1. Ejecuta la celda de definición del modelo.
2. Aquí se descarga la base del modelo preentrenado de Google (`MobileNetV2`) y se le acopla una capa final adaptada a nuestras 3 clases.

### Paso 4: Entrenar el Modelo
1. Ejecuta la celda de entrenamiento (`modelo.fit`).
2. Verás el progreso durante **8 épocas**. La precisión aumentará gradualmente hasta estabilizarse cerca del **94% - 100%**.

### Paso 5: Evaluar con Gráficas
1. Ejecuta la celda de evaluación gráfica.
2. Esto generará:
   * Una **gráfica de exactitud** para contrastar el entrenamiento contra la validación.
   * Una **Matriz de Confusión** que te mostrará de forma visual en cuáles imágenes acertó el modelo y en cuáles se confundió.

### Paso 6: Probar con Nuevas Fotos
1. Ejecuta la última celda de pruebas.
2. Sube una o varias imágenes nuevas (incluso un archivo `.zip` con fotos nuevas) que no hayan estado en el set de entrenamiento.
3. El modelo procesará cada foto y te mostrará la imagen en pantalla con la predicción calculada y su respectivo porcentaje de seguridad.
```
