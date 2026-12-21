# Bueno-

Este repositorio contiene un cliente Android de Hermes para Ollama en `Nous-Hermes-3-main.zip`.

## Usar la app

1. En el equipo servidor, instala y ejecuta Ollama; instala el modelo con `ollama pull hermes3`.
2. Permite conexiones desde la red local en Ollama y asegúrate de que el teléfono y el servidor estén en la misma red.
3. En Android, abre la app y configura la URL del servidor, por ejemplo `http://192.168.1.20:11434`, y el nombre del modelo instalado.
   En el emulador Android, `http://10.0.2.2:11434` apunta al equipo anfitrión.
4. Envía mensajes; la conversación se guarda localmente y **Nuevo chat** la borra.

No expongas el puerto de Ollama directamente a Internet: esta app no proporciona autenticación para el servidor.

## Obtener el APK

En **Actions → Zip a APK**, ejecuta el workflow con `Nous-Hermes-3-main.zip`. Al finalizar, descarga el artefacto `apk-debug` para instalar la app y `android-source-zip` para obtener el proyecto Android.
