# NEXUS 360 Android

Centro de mando local para organizar y abrir aplicaciones Android y enlaces HTTPS. Gratuito, de código abierto y sin cuentas, publicidad ni API de pago obligatoria.

**Versión: 1.0.0, edición básica.** Esta rama contiene Android. La edición Windows y sus publicaciones están en [main](https://github.com/NeandertalXXI/NEXUS360/tree/main).

## Descargar e instalar

- **[Descargar APK 1.0.0](https://github.com/NeandertalXXI/NEXUS360/raw/refs/heads/android/NEXUS360_Android_1.0.0_STABLE.apk)**
- [Descargar instalación en ZIP](https://github.com/NeandertalXXI/NEXUS360/raw/refs/heads/android/NEXUS360_Android_1.0.0_STABLE_Instalacion.zip)
- [Descargar código fuente completo](https://github.com/NeandertalXXI/NEXUS360/raw/refs/heads/android/NEXUS360_Android_1.0.0_PUBLICO.zip)

Android 8.0 o posterior es el mínimo de compilación. Se ha comprobado el flujo básico en un Samsung S24 Ultra; no se ha probado cada versión o fabricante. Revisa [VALIDATION.md](VALIDATION.md) para el alcance real de las pruebas.

Abre la APK desde tu navegador o gestor de archivos. Si actualizas una instalación de esta misma distribución, instala encima de la existente **sin desinstalar ni borrar datos**. La identidad y firma son compatibles con RC1. El primer inicio de una instalación nueva muestra un perfil vacío, sin aplicaciones preconfiguradas.

Si descargaste el ZIP, extráelo y abre la APK. Ante un bloqueo de seguridad, revisa el origen y el mensaje; conserva las protecciones del dispositivo.

## Funciones

- Vista orbital con seis accesos por página y vista de tarjetas.
- Añadir aplicaciones instaladas y enlaces HTTPS, editar nombres y categorías.
- Favoritos, búsqueda, filtros y orden manual.
- Perfiles locales independientes: hasta 20 perfiles y 500 accesos combinados.
- Exportación JSON e importación como perfiles nuevos, sin reemplazar los existentes.
- Accesos importados desactivados hasta revisarlos y activarlos individualmente.
- Tarjetas automáticas en horizontal o con texto grande; animación ambiental opcional.

**Interacción visual de 1.0:** se seleccionan accesos con botones; la órbita es decorativa. El giro por arrastre, los gestos de zoom y la reordenación directa dentro de la órbita forman parte de la [evolución prevista](ROADMAP.md).

## Privacidad

La APK no solicita permisos Android ni permiso de Internet. Los enlaces se abren en otra aplicación, con sus propias condiciones y permisos. Los perfiles permanecen en el almacenamiento privado de NEXUS.

Los respaldos JSON no están cifrados: contienen nombres y destinos. Guárdalos en privado. El selector de archivos puede ofrecer proveedores de nube; la ubicación la eliges tú. No se incluyen las aplicaciones vinculadas ni sus datos, documentos o sesiones.

La distribución contiene un catálogo inicial vacío. Las claves de firma, contraseñas, perfiles, respaldos privados y documentos internos no forman parte del repositorio.

## Compilar

Requisitos: JDK 17 y Android SDK 36. Acepta las licencias oficiales de las herramientas. El wrapper fija Gradle 8.11.1 y comprueba su SHA-256.

```sh
unzip NEXUS360_Android_1.0.0_PUBLICO.zip
cd NEXUS360_Android
./gradlew assembleDebug
```

En Windows usa `gradlew.bat assembleDebug`. La variante debug usa la firma local de desarrollo y no puede actualizar una APK firmada con otra clave. Utiliza un emulador o dispositivo de laboratorio para desarrollar; conserva tus respaldos antes de cambiar de instalación.

La APK distribuida se compiló con `tools/build-sdk.sh`, JDK 21.0.2 y herramientas oficiales SDK 36.0.0/plataforma 36 r2. El script requiere una clave propia y variables ANDROID_HOME, NEXUS_KEYSTORE y NEXUS_PASSWORD_FILE. No se distribuye la clave privada oficial.

## Pruebas y límites

`tools/test-catalog.sh` ejecuta 55 comprobaciones del catálogo y requiere JSON_JAR apuntando a JSON-java 20240303, solo para pruebas JVM. Android utiliza su propia biblioteca JSON. Las pruebas instrumentadas se compilan mediante `tools/build-device-checks.sh`; son destructivas para los perfiles de la instalación de prueba y solo deben ejecutarse en laboratorio vacío.

No convierte programas Windows en aplicaciones Android. No incluye sincronización con PC, imágenes personalizadas, widgets, asistente IA o control remoto. El formato de respaldo Android no importa los respaldos Windows.

## Licencia y contribuciones

Código original GPL-3.0-o-posterior. El wrapper Gradle conserva Apache-2.0; ver [THIRD_PARTY.md](THIRD_PARTY.md). No se redistribuyen SDK, JDK ni imágenes de emulador. Los avisos de copyright de cada componente se conservan.

Puedes informar incidencias en [Issues](https://github.com/NeandertalXXI/NEXUS360/issues), indicando Android, versión de NEXUS, modelo del dispositivo y pasos para reproducirlas. Revisa los registros antes de compartirlos: no publiques tus perfiles ni destinos privados.
