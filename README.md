# Bueno Gemini

App Android de chat de texto e imágenes mediante Google Gemini API. **Usa tu propia clave API de Google AI Studio**; no viene ninguna clave incluida en el APK o el repositorio.

## Usar la app

1. Ejecuta **Actions → Zip a APK** con `Nous-Hermes-3-main.zip` y descarga el artefacto `apk-debug`.
2. Obtén una clave API de Google AI Studio.
3. En la app, pega la clave y pulsa **Guardar clave**. Se cifra en el dispositivo usando Android Keystore.
4. Pulsa **Foto** para adjuntar una imagen; escribe la pregunta y envía el mensaje. La app usa el modelo `gemini-2.5-flash`.

**Privacidad y coste:** al enviar, Google recibe el mensaje y las imágenes adjuntas del historial reciente. Las solicitudes consumen la cuota de tu clave y pueden generar cargos según la cuenta y las condiciones de Google. El botón **Borrar clave** elimina la clave almacenada. La copia de imagen que se envía se reduce a un máximo de 1536 píxeles.
