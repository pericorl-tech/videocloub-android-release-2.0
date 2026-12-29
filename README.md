# VideoCloub Android 2.0.3

[Publicación oficial y archivos de la versión 2.0.3](https://github.com/pericorl-tech/videocloub-android-release-2.0/releases/tag/v2.0.3)

[**Descargar VideoCloub para Android**](https://github.com/pericorl-tech/videocloub-android-release-2.0/releases/download/v2.0.3/VideoCloub-2.0.3-android.apk) · [Descarga alternativa](https://app.videocloub.com/videocloub.apk)

## Novedades de la compilación 17

- La aplicación busca el servidor en la red de casa y comprueba la conexión al volver desde otra aplicación.
- Durante la reproducción, abre el engranaje y elige **Al cambiar de aplicación → Seguir en ventana flotante** para continuar viendo el vídeo en equipos compatibles.
- Core 2.0.3 puede ofrecer la APK firmada al conectar, incluso cuando conserva una versión anterior en su caché. Los cambios de red pueden causar una breve pausa.

## Cómo actualizar

Conecta al servidor y deja la aplicación abierta sin reproducir vídeo. Si el servidor permite la actualización en la red actual, VideoCloub prepara la descarga. Android puede pedir permiso para instalar y cerrar la aplicación al actualizar. Vuelve a abrirla y comprueba que aparece **2.0.3 (17)** en los ajustes de Android.

Para actualizar a mano, instala la APK sobre la versión anterior sin borrar los datos. Mantiene el identificador `com.videocloub.piloto` y el certificado de las compilaciones 15 y 16. Requiere Android 9 o posterior, un WebView actualizado y arquitectura `arm64-v8a` o `x86_64`.

[Manual de Android](https://videocloub.com/docs/manual/#5-instalar-la-apk-de-android) · [Vincular el hogar](https://videocloub.com/docs/instalacion/#vincular-android)

Los archivos `stable.json` e `interface.json` contienen los metadatos firmados del canal estable. Para instalar en el teléfono basta la APK.
