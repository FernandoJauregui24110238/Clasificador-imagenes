# Reconocedor de objetos: Control, mouse y teclado

Elaborado por: Fernando Jauregui Vazquez | Registro: 24110238 | Grupo: 6E

## Resumen rápido

| Dato | Resultado |
|---|---|
| Objetos que reconoce | Control, mouse y teclado |
| Fotos en total | 90 |
| Exactitud con las fotos de entrenamiento | 100% |
| Exactitud con las fotos de validación | 94.44% |
| Fotos nuevas probadas | 15 (5 por objeto), acertó [X] |

## ¿De qué trata?
Quise que una computadora distinguiera tres objetos que uso todos los días. Para lograrlo trabajé en Google Colab y aproveché una red neuronal que ya venía entrenada (MobileNetV2), enseñándole a reconocer solo mis tres objetos.

## ¿Cómo armé mis fotos?
Tomé 30 fotos de cada objeto con mi celular, cambiando el ángulo, el fondo y la luz. En total fueron 90. El 80% (72 fotos) sirvió para que el modelo aprendiera y el otro 20% (18 fotos) lo guardé para ponerlo a prueba.

## ¿Qué tan bien funcionó?

### ¿Dónde acertó y dónde falló?
![Matriz de confusión](Matriz.png)

De las 18 fotos de validación acertó 17. Con el control y el teclado no tuvo ningún problema; el único error fue con el mouse.

### ¿Cómo fue mejorando?
![Gráfica de exactitud](Grafica.png)

La línea de entrenamiento llegó al 100% y la de validación quedó en 94.44%.

## Pruebas con fotos que nunca había visto
Para confirmar que no solo se aprendió las fotos del dataset, le mostré 15 imágenes nuevas, 5 de cada objeto, y acertó [X] de 15.

### Control
![control 1](WhatsApp%20Image%202026-12-08%20at%206.30.46%20PM%20%281%29.jpeg)
![control 2](WhatsApp%20Image%202026-12-08%20at%206.30.46%20PM%20%282%29.jpeg)
![control 3](WhatsApp%20Image%202026-12-08%20at%206.30.46%20PM%20%283%29.jpeg)
![control 4](WhatsApp%20Image%202026-12-08%20at%206.30.46%20PM%20%284%29.jpeg)
![control 5](WhatsApp%20Image%202026-12-08%20at%206.30.46%20PM.jpeg)

### Mouse
![mouse 1](WhatsApp%20Image%202026-12-08%20at%206.31.19%20PM.jpeg)
![mouse 2](WhatsApp%20Image%202026-12-08%20at%206.31.20%20PM%20%281%29.jpeg)
![mouse 3](WhatsApp%20Image%202026-12-08%20at%206.31.20%20PM%20%282%29.jpeg)
![mouse 4](WhatsApp%20Image%202026-12-08%20at%206.31.20%20PM%20%283%29.jpeg)
![mouse 5](WhatsApp%20Image%202026-12-08%20at%206.31.20%20PM.jpeg)

### Teclado
![teclado 1](WhatsApp%20Image%202026-12-08%20at%206.31.54%20PM%20%281%29.jpeg)
![teclado 2](WhatsApp%20Image%202026-12-08%20at%206.31.54%20PM%20%282%29.jpeg)
![teclado 3](WhatsApp%20Image%202026-12-08%20at%206.31.54%20PM%20%283%29.jpeg)
![teclado 4](WhatsApp%20Image%202026-12-08%20at%206.31.54%20PM%20%284%29.jpeg)
![teclado 5](WhatsApp%20Image%202026-12-08%20at%206.31.54%20PM.jpeg)
