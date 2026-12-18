# Mi comparativa base frente a ajustado

He entrenado con 16 ejemplos durante 12 épocas en cuda. El entrenamiento ha tardado 118.1 segundos. La pérdida media ha pasado de 2.4299 en la primera época a 0.0022 en la última.

Con las mismas cuatro imágenes y la misma pregunta, he obtenido JSON válido en 0/4 casos con el modelo base y en 4/4 con el ajustado. El esquema exacto aparece en 0/4 frente a 4/4; los dos valores correctos, en 0/4 frente a 4/4.

He observado una mejora del formato en esta muestra. No considero que un JSON correcto garantice una lectura correcta de la imagen. Mis imágenes son sintéticas y muy sencillas; necesitaría más ejemplos y pruebas reales para generalizar. He realizado QLoRA en Colab con el modelo de lenguaje cuantizado a 4 bits y la visión congelada.

La medida de contenido exige también un JSON con el esquema correcto. El modelo base reconoce las figuras en texto libre; el cero de esta medida no significa ausencia de reconocimiento visual.

## test_00

![Imagen](../datos/imagenes/test_00.png)

**Pregunta:** What shape and color are shown in the image?

**Base:**
```text
The image contains a circle.
```

**Ajustado:**
```text
{"shape": "circle", "color": "red"}
```

**Esperado:** `{"shape": "circle", "color": "red"}`

## test_01

![Imagen](../datos/imagenes/test_01.png)

**Pregunta:** What shape and color are shown in the image?

**Base:**
```text
The image contains a square with a blue color.
```

**Ajustado:**
```text
{"shape": "square", "color": "blue"}
```

**Esperado:** `{"shape": "square", "color": "blue"}`

## test_02

![Imagen](../datos/imagenes/test_02.png)

**Pregunta:** What shape and color are shown in the image?

**Base:**
```text
The image contains a circle.
```

**Ajustado:**
```text
{"shape": "circle", "color": "green"}
```

**Esperado:** `{"shape": "circle", "color": "green"}`

## test_03

![Imagen](../datos/imagenes/test_03.png)

**Pregunta:** What shape and color are shown in the image?

**Base:**
```text
The image contains a yellow square.
```

**Ajustado:**
```text
{"shape": "square", "color": "yellow"}
```

**Esperado:** `{"shape": "square", "color": "yellow"}`