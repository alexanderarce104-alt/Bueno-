# Bueno-

Este repositorio contiene una app Android de Hermes 3 con inferencia local. Descarga una vez un modelo GGUF cuantizado y genera las respuestas en el teléfono con `llama.cpp`; los mensajes no se envían a una API.

## Usar la app

1. Instala el APK `apk-debug` desde el workflow de GitHub Actions en un teléfono ARM64 con Android 13 o posterior.
2. Asegúrate de tener al menos 6 GB libres y, preferiblemente, 8 GB de RAM o más.
3. Conéctate a Wi-Fi y pulsa el botón de descarga para obtener Hermes 3 8B Q4_K_M (aprox. 5 GB).
4. Cuando la app indique que el modelo está listo, puedes desconectarte de Internet: la inferencia es local.

La descarga inicial obtiene los pesos desde Hugging Face. El APK no incluye el modelo; se guarda en el almacenamiento privado de la app y se elimina al desinstalarla. Revisa los términos de licencia del modelo antes de distribuir sus pesos.

## Compilar

En **Actions → Zip a APK**, ejecuta el workflow con `Nous-Hermes-3-main.zip`. El workflow compila `llama.cpp` para Android ARM64, publica el APK en `apk-debug` y adjunta el código fuente como `android-source-zip`.
