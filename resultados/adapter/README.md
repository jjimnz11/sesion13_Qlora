# Mi adapter QLoRA

He entrenado este adapter sobre SmolVLM-256M-Instruct en una Tesla T4 de Colab. He usado 16 ejemplos de imagen y pregunta para aprender una respuesta JSON con las claves `shape` y `color`.

He cuantizado el modelo de lenguaje a 4 bits NF4 y he ajustado las proyecciones de atención con LoRA de rango 8, alpha 16 y dropout 0,05 durante 12 épocas. He mantenido congelada la parte visual.

`adapter_model.safetensors` contiene las matrices entrenadas; no es un modelo completo. Para utilizarlo necesito el modelo base y la configuración de cuantización que he guardado en `../configuracion.json`. He incluido también los archivos del procesador y del tokenizador.

He obtenido el formato y los valores correctos en cuatro imágenes reservadas. No considero esta prueba una garantía de funcionamiento con imágenes reales o categorías nuevas.
