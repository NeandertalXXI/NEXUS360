# Validación de 1.0.0

## Ejecutado

- Compilación completa de Java, recursos y DEX con JDK 21.0.2 y herramientas oficiales de Android.
- 55/55 comprobaciones JVM del catálogo aprobadas en 1.0.0.
- Las mismas 55/55 comprobaciones pasaron como DEX en Android 16 para RC1. Catalog.java y Store.java no han cambiado entre RC1 y 1.0.0. No se atribuye ese registro a una ejecución nueva de la interfaz 1.0.
- APK verificada con apksigner, firmas v2/v3. Inspección binaria con aapt2: paquete org.neandertalxxi.nexus360, versionCode 2, versionName 1.0.0, mínimo 26, objetivo 36 y ningún permiso solicitado.
- Comparación con RC1: mismo identificador y certificado, versión de código incrementada 1 → 2, mismo formato y rutas del catálogo.
- Prueba manual del flujo básico de RC1 en Samsung S24 Ultra: arranque, alta de una aplicación instalada, apertura de esa aplicación y persistencia del acceso al cerrar/reabrir NEXUS.

## Pendiente o no observado

- Actualización efectiva 1.0.0 sobre RC1 en el dispositivo y recorrido completo de exportación/restauración con el selector de archivos.
- Matriz ampliada de perfiles, cancelaciones, accesibilidad, orientación, versiones Android, fabricantes y otros perfiles del sistema.
- Los tests instrumentados de Activity y AtomicFile están compilados, pero no se ejecutaron automáticamente: el emulador sin aceleración KVM reinició el framework por Watchdog antes de instalar NEXUS. Las pruebas DEX del catálogo sí se ejecutaron.
- Gradle no se ejecutó en el entorno de creación de esta APK; la ruta utilizada fue tools/build-sdk.sh.

La 1.0.0 es una edición básica con estas evidencias y límites, no una certificación de toda la matriz de dispositivos o funciones. Los checksums descargables están en downloads/SHA256SUMS.txt. Instala actualizaciones sin desinstalar ni borrar datos; preserva tus respaldos.
