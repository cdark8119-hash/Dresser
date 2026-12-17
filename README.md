# Drizer — proyecto Android inicial

Drizer es una primera versión Android con:
- Acceso a Deezer mediante su web/app oficial.
- Selector de archivos de audio del teléfono.
- Reproducción local básica de archivos compatibles.

## Limitación importante de Deezer
Esta versión no inicia sesión dentro de Deezer, no reproduce el catálogo de Deezer dentro de Drizer y no descarga canciones de Deezer. Deezer no está aceptando actualmente nuevos registros de aplicaciones para su API y su API pública no ofrece reproducción completa para reproductores de terceros. Las descargas sin conexión del catálogo deben hacerse desde las funciones oficiales de Deezer y según el plan y las condiciones del servicio.

## Requisitos para compilar
- Android Studio (versión reciente).
- JDK 17.
- Android SDK Platform 35.
- Conexión a Internet durante la primera sincronización de Gradle.

## Abrir y compilar
1. Descomprime `Drizer-Android.zip`.
2. Abre Android Studio.
3. Selecciona **Open** y elige la carpeta `Drizer`.
4. Espera a que termine **Gradle Sync**.
5. Conecta el teléfono Android con depuración USB activada, o crea un emulador.
6. Pulsa **Run ▶** para instalar Drizer.

Para generar un APK:
1. En Android Studio abre **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
2. Al terminar, pulsa el enlace **locate** que aparece en la notificación de compilación.
3. El APK de depuración suele quedar en `app/build/outputs/apk/debug/app-debug.apk`.

## Uso
- **Abrir Deezer**: abre Deezer en el navegador o en la aplicación instalada.
- **Elegir música del teléfono**: permite seleccionar un archivo de audio al que tengas derecho de acceso.
- Usa reproducir/pausar y detener para controlar el archivo local.

## Próximas mejoras posibles
- Reproducción en segundo plano mediante un servicio multimedia y notificación.
- Biblioteca local con carátulas, búsqueda y listas.
- Integración oficial con Deezer si Deezer vuelve a habilitar el registro de aplicaciones y concede las credenciales y permisos necesarios.
