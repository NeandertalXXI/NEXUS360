# Procedencia y licencias

El código de `app/src/main/java` y sus recursos son originales para NEXUS 360, GPL-3.0-o-posterior. No se incorporó código de los repositorios estudiados. Comparación exploratoria previa: Vulcan, Kvaesitso, Pixel Tag Drawer, AppStow, Pie Launcher, Focus Launcher y bibliotecas de menús circulares. Sus proyectos conservan sus marcas y licencias.

`gradlew`, `gradlew.bat` y `gradle/wrapper/gradle-wrapper.jar`: wrapper oficial Gradle 8.11.1, obtenido del repositorio https://github.com/gradle/gradle/tree/v8.11.1, copyright de sus respectivos autores, Apache License 2.0 (`LICENSE-Gradle-Apache-2.0.txt`). Las cabeceras originales de los scripts se conservan. La distribución Gradle conserva sus propios avisos.

La compilación usa herramientas oficiales de Android y JDK. No se redistribuye el SDK, JDK, emulador ni imagen de sistema. Se deben aceptar sus licencias originales para instalarlos. La APK utiliza únicamente las bibliotecas del sistema Android.

Las pruebas JVM del catálogo usaron JSON-java 20240303, https://github.com/stleary/JSON-java (dominio público), solo en el entorno de pruebas; no se empaqueta ni se necesita en ejecución Android. Las pruebas instrumentadas utilizan `org.json` de Android. No se incluye la biblioteca descargada en este paquete.
