# VideoCloub Android 2.0.2

[Publicación oficial y archivos de la versión 2.0.2](https://github.com/pericorl-tech/videocloub-android-release-2.0/releases/tag/v2.0.2)

[**Descargar la APK firmada para Android**](https://github.com/pericorl-tech/videocloub-android-release-2.0/releases/download/v2.0.2/VideoCloub-2.0.2-android.apk) · [Descarga alternativa](https://app.videocloub.com/videocloub.apk)

## Novedades

La compilación 15 actualiza la interfaz firmada y el acceso al hogar por el canal directo. Actualiza también Core a 2.0.2 para usar el nuevo instalador de plugins desde una sesión adulta en casa. La interfaz incluye promociones propias y estadísticas agregadas, con exclusión de perfiles infantiles.

En **Ajustes → Plugins**, selecciona un archivo `.vcp` o `.zip`. En la primera instalación de un plugin de terceros con firma válida, verás marcados la confianza en el firmante y los permisos compatibles. Comprueba la huella, revisa los permisos opcionales y pulsa **Aceptar, instalar y activar**. Si cambia el firmante, tendrás que aceptar expresamente la nueva clave. Los paquetes sin firma conservan el modo restringido.

La compilación **15** funciona con Android 9 o posterior en `arm64-v8a` y `x86_64`. Actualiza Android System WebView. Mantiene el identificador `com.videocloub.piloto` y la firma de instalación anterior.

1. Actualiza [Core 2.0.2](https://github.com/pericorl-tech/videocloub-release-2.0/releases/tag/v2.0.2) y activa HTTPS en casa. Instala la APK 15 sobre la anterior. La actualización conserva el identificador y el certificado de las compilaciones 13 y 14.
2. Abre VideoCloub en la wifi de casa. La APK busca el servidor automáticamente y comprueba su identidad. Si usas otro puerto o una instalación anterior, puedes escanear el QR del panel de Core.
3. Confirma el hogar y entra con tu usuario y contraseña. Core firma su ficha automáticamente. La APK incluye la interfaz firmada para poder entrar sin Internet. El alias puede seguir siendo privado.
4. Si necesitas entrar desde fuera, coteja la referencia en **Conexión** y autoriza ese dispositivo en el panel del hogar. La APK da prioridad a la red local y prueba la conexión exterior cuando sales de casa.

[Manual de Android](https://videocloub.com/docs/manual/#5-instalar-la-apk-de-android) · [Vincular el hogar](https://videocloub.com/docs/instalacion/#vincular-android)

Los archivos `stable.json` e `interface.json` son metadatos firmados del canal de distribución. Para instalar en el teléfono basta la APK.

SHA-256 del certificado de firma Android

`1753090ff61dd36dd3ad2cca931029c3fccbfded666d7028335fe81ed2ec243b`

[Comprobar archivos con SHA-256](https://github.com/pericorl-tech/videocloub-android-release-2.0/releases/download/v2.0.2/SHA256SUMS.txt) · [Manual de usuario](https://videocloub.com/docs/manual/) · [Manual en PDF](https://videocloub.com/assets/manual-videocloub-2.0.2.pdf)

## VideoCloub 2.0.2

[Core](https://github.com/pericorl-tech/videocloub-release-2.0/releases/tag/v2.0.2) · [Abrir Web](https://app.videocloub.com/) · [Android](https://github.com/pericorl-tech/videocloub-android-release-2.0/releases/tag/v2.0.2) · [Web oficial](https://videocloub.com/) · [Ayuda](https://videocloub.com/quienes-somos/#contacto)
