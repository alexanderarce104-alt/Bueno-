# Bueno-

Este repositorio contiene una app Android de chat visual con **inferencia local, sin API**. Usa Qwen2.5-VL y `llama.cpp` para analizar texto e imágenes en el propio teléfono.

## Usar la app

1. Descarga el APK `apk-debug` desde el workflow de GitHub Actions e instálalo en un teléfono ARM64 con Android 13 o posterior.
2. Deja al menos 8 GB de almacenamiento libre; se recomiendan 8 GB de RAM o más.
3. Conéctate a Internet una vez y descarga Qwen2.5-VL 7B cuantizado y su proyector visual (unos 6 GB en total).
4. Después de la descarga, el análisis de fotos y las respuestas funcionan en el teléfono, sin enviar imágenes o mensajes a APIs.
5. Pulsa **Foto**, elige una imagen y escribe una pregunta. También puedes enviar la foto sin texto para pedir una descripción.

Internet solo se necesita para la descarga inicial del modelo. Los archivos del modelo y las fotos permanecen en almacenamiento local. Consulta los términos de licencia del modelo antes de distribuir sus pesos.

## Compilar

En **Actions → Zip a APK**, ejecuta el workflow con `Nous-Hermes-3-main.zip`. El workflow compila el runtime multimodal para Android ARM64, publica el APK en `apk-debug` y adjunta el código fuente como `android-source-zip`.
