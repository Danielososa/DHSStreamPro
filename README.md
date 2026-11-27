# DHS Stream para Android

Proyecto Android Studio que empaqueta el archivo `tvmaze.html` como una aplicación Android mediante WebView. Mantiene la interfaz y la lógica web de DHS Stream; no reconstruye la aplicación desde cero.

## Requisitos
- Android Studio reciente (recomendado Ladybug o posterior).
- JDK 17.
- Android SDK Platform 35 y Build Tools correspondientes.
- Conexión a Internet para sincronizar Gradle y para que funcionen TVmaze, IPTV-org, imágenes, Font Awesome, HLS.js y las transmisiones.

## Abrir y generar el APK
1. Descomprimir `DHSStreamAndroid.zip`.
2. Abrir en Android Studio la carpeta `DHSStreamAndroid` (la que contiene `settings.gradle.kts`).
3. Aceptar la sincronización de Gradle e instalar los componentes del SDK que solicite.
4. Para generar APK: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. Android Studio mostrará un aviso con el enlace **locate** para encontrar `app-debug.apk`.
6. Copiar el APK al teléfono Android, abrirlo y permitir la instalación desde esa fuente si Android lo solicita.

## Notas
- La app requiere Internet. El APK contiene la página, pero los catálogos, guías, logos, librerías externas y streams se consultan en línea.
- La disponibilidad y reproducción de cada canal dependen de que su stream público esté activo y permita reproducción desde el dispositivo.
- Se corrigió el selector de países del HTML: cada opción usa su código real (`c.code`) en vez de asignar `CL` a todos los países.
- Identificador Android: `com.dhsstream.app`.
