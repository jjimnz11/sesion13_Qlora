# Sesión 13 · Mi fine-tuning multimodal con QLoRA

**Jesús Jiménez**

He ajustado SmolVLM-256M-Instruct para que responda a una imagen y una pregunta con un JSON fijo. He preparado 16 ejemplos de entrenamiento y he reservado otras 4 imágenes para comparar el modelo base y el ajustado. He ejecutado la práctica en Google Colab con una GPU Tesla T4 y he conservado las salidas reales del notebook.

## Qué he querido conseguir

He elegido una tarea visual sencilla: identificar la forma y el color de una figura. Mi pregunta es siempre **“What shape and color are shown in the image?”** y mi formato objetivo es:

```json
{"shape": "circle", "color": "red"}
```

No pido JSON en la pregunta. Enseño el formato mediante las respuestas de entrenamiento y después compruebo si el modelo lo mantiene con otras imágenes. He usado inglés para la pregunta y las etiquetas porque es el idioma principal de este modelo pequeño.

## Cómo he preparado los datos

He generado imágenes RGB de círculos y cuadrados en cuatro colores: rojo, azul, verde y amarillo. Cada ejemplo incluye la imagen, la pregunta y su respuesta correcta. He usado dos posiciones y tamaños por combinación para obtener 16 ejemplos de entrenamiento.

He reservado cuatro imágenes con otra posición y otro tamaño. He comprobado que no hay imágenes duplicadas entre entrenamiento y prueba. Las categorías ya aparecen en el entrenamiento: evalúo variaciones de figuras conocidas, no categorías nuevas.

El modelo recibe los píxeles y la pregunta; no recibe el nombre del archivo ni la respuesta esperada. He guardado las imágenes en `datos/imagenes/` y los ejemplos en `datos/train.jsonl` y `datos/test.jsonl`.

## Cómo he entrenado

He cargado 210 capas lineales del modelo de lenguaje a 4 bits con NF4 y doble cuantización. He mantenido congeladas y sin cuantizar la visión y la conexión con el lenguaje. Sobre el modelo de lenguaje he entrenado un adapter LoRA en las proyecciones de atención.

| Parámetro | Mi configuración |
|---|---|
| Modelo | SmolVLM-256M-Instruct |
| Entorno | Google Colab, Tesla T4 |
| Método | QLoRA, lenguaje a 4 bits NF4 |
| Cálculo | Float16 con escalado de gradientes |
| Ejemplos / épocas | 16 / 12 |
| Batch / acumulación | 1 imagen / 4 pasos |
| Learning rate | 0,0003 |
| Rango / alpha / dropout | 8 / 16 / 0,05 |
| Parámetros entrenables | 921.600, aproximadamente el 0,36 % |
| Duración del entrenamiento | 118,1 segundos |
| Pérdida media, primera → última época | 2,4299 → 0,0022 |

He calculado la pérdida solo sobre la respuesta, enmascarando la imagen y la pregunta. He guardado los parámetros, las versiones de las librerías y la revisión del modelo en `resultados/configuracion.json`, y las pérdidas por época en `resultados/historial.json`.

## Qué he obtenido

He utilizado las mismas cuatro imágenes, la misma pregunta y la misma generación sin muestreo antes y después del ajuste. Comparo el modelo base cuantizado con ese mismo modelo más el adapter.

| Comprobación sobre las 4 imágenes | Base | Ajustado |
|---|---:|---:|
| JSON válido sin texto adicional | 0/4 | 4/4 |
| Claves exactas `shape` y `color`, con valores de texto | 0/4 | 4/4 |
| JSON con forma y color correctos | 0/4 | 4/4 |

La última medida exige también el formato. No interpreto el cero del modelo base como que no reconoce las figuras: identifica las formas en texto libre y menciona el color de ambos cuadrados.

Por ejemplo, con el círculo rojo y la pregunta **“What shape and color are shown in the image?”**, he obtenido:

**Modelo base:**

```text
The image contains a circle.
```

**Modelo ajustado:**

```json
{"shape": "circle", "color": "red"}
```

He observado que el ajuste consigue una respuesta consistente y añade los dos campos correctos en estas cuatro pruebas. Puedo consultar todas las imágenes y respuestas en [mi comparativa completa](resultados/comparativa.md).

## Qué incluyo en esta carpeta

| Archivo o carpeta | Qué contiene |
|---|---|
| `sesion13_qlora_colab.ipynb` | Mi notebook ejecutado, con las salidas y la conclusión |
| `datos/` | Mis 16 ejemplos de entrenamiento y 4 de prueba, con sus imágenes |
| `resultados/comparativa.md` | Las cuatro comparaciones con las respuestas originales |
| `resultados/comparativa.json` y `metricas.json` | Las respuestas y medidas en formato estructurado |
| `resultados/configuracion.json` e `historial.json` | La configuración y el registro de entrenamiento |
| `resultados/adapter/` | El adapter entrenado y el procesador |

Para repetir la práctica, abro el notebook en Colab, selecciono una GPU T4 y ejecuto las celdas en orden. La primera celda instala las dependencias y el propio notebook genera los datos. Los archivos de resultados se guardan en `/content/sesion13_qlora/` durante esa ejecución.

## Mi conclusión

He conseguido adaptar el formato de respuesta con un dataset pequeño y entrenando solo una parte reducida de los parámetros. He preparado un dataset multimodal, ejecutado el entrenamiento QLoRA y comparado el resultado con el modelo base usando exactamente las mismas entradas.

Mi evaluación es limitada: las imágenes son sintéticas, sencillas y solo he probado cuatro casos. No puedo asegurar que el resultado se mantenga con fotografías, fondos distintos o categorías nuevas. Para comprobarlo ampliaría el conjunto de prueba y revisaría por separado el formato y la interpretación visual.
