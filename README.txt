ESCUELA CADISTA PR - AI FOOTBALL CAMERA V1

Esta es una primera base Android nativa:
- Vista previa de la cámara trasera en horizontal.
- Grabación Full HD con CameraX.
- Inicio y finalización manual.
- Guardado en Movies/EscuelaCadistaPR, visible desde la galería/archivos.

IMPORTANTE:
Esta V1 todavía NO detecta ni sigue el balón con IA y NO controla un soporte motorizado.
El detector de balón requiere integrar y probar un modelo de visión entrenado para fútbol.
El trípode normal no puede girar físicamente. Para seguimiento físico hará falta un gimbal/soporte motorizado compatible y su SDK o protocolo de control.

CÓMO ABRIR:
1. Descomprime el ZIP en un ordenador.
2. Instala Android Studio.
3. En Android Studio, elige Open y selecciona la carpeta AI_Football_Camera_V1.
4. Deja que Gradle sincronice las dependencias.
5. Conecta el Android por USB con depuración USB activada.
6. Pulsa Run.
7. Acepta los permisos de cámara y micrófono.

Requisitos:
- Android Studio reciente.
- JDK 17.
- Android 8.0 o posterior (API 26).
- La compilación requiere conexión a Internet para descargar dependencias de Gradle.

Siguiente desarrollo:
1. Integrar análisis de imagen y modelo de detección del balón.
2. Añadir seguimiento digital y reencuadre.
3. Añadir selección/configuración de soporte motorizado compatible.
4. Pruebas reales en un campo de fútbol.

COMPILAR EL APK DESDE EL MÓVIL MEDIANTE GITHUB ACTIONS:
1. Crea una cuenta gratuita en GitHub con tu Gmail (si todavía no tienes una).
2. Crea un repositorio nuevo, por ejemplo escuela-cadista-camera.
3. Sube el contenido de esta carpeta al repositorio, conservando las carpetas y el archivo .github/workflows/build-apk.yml.
4. Abre la pestaña Actions del repositorio.
5. Espera a que termine el flujo Build Android APK.
6. Abre la ejecución terminada y descarga el artefacto escuela-cadista-pr-debug-apk.
7. Descomprime el artefacto y abre app-debug.apk en el Xiaomi para instalarlo.
La compilación en GitHub requiere conexión a Internet. No compartas contraseñas ni claves.
