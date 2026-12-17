# CarnicStock Mobile

Proyecto Android nativo en Kotlin + Jetpack Compose con persistencia local Room/SQLite.

## Entorno configurado

- Gradle: 9.3.1
- Android Gradle Plugin: 9.1.1
- Kotlin integrado de AGP: 2.2.10
- Compose Compiler plugin: 2.2.10
- KSP: 2.3.4
- Room: 2.8.5
- Compose BOM: 2026.12.00
- compileSdk / targetSdk: 36
- minSdk: 26
- Gradle ejecutado con JDK 25.0.3 (configurable en Android Studio)

AGP 9.x incorpora Kotlin integrado. Por eso este proyecto NO aplica `org.jetbrains.kotlin.android`.

## Módulos incluidos

1. Dashboard con resumen de productos, cajas, lotes y movimientos.
2. Catálogo de productos con categoría y stock mínimo.
3. Registro de lotes con código, fechas, cantidad y campos de mueble/posición.
4. Registro de entradas.
5. Registro de salidas con FIFO real, dentro de una transacción Room.
6. Historial de movimientos.
7. Reportes de existencias, entradas, salidas y alertas de stock bajo/lotes vencidos.

## Abrir en Android Studio

1. Extrae el ZIP en una carpeta local, por ejemplo `C:\AndroidProjects\CarnicStockMobile`.
2. En Android Studio selecciona **File > Open** y elige la carpeta `CarnicStockMobile`.
3. En **Settings > Build Tools > Gradle**, selecciona tu JDK 25.0.3 como Gradle JDK.
4. Asegúrate de tener instalado Android SDK Platform 36 desde SDK Manager.
5. Acepta la sincronización y espera la descarga de Gradle/dependencias.
6. Ejecuta **Build > Make Project** y después Run.

El primer Sync requiere conexión a Internet para descargar Gradle y dependencias de Google Maven/Maven Central.

## Notas

- Los campos de fecha deben escribirse como `AAAA-MM-DD`; este formato permite ordenar cronológicamente los lotes.
- El FIFO consume primero los lotes con fecha de empaque más antigua y valida que exista stock suficiente.
- La base de datos se guarda localmente en el dispositivo como `carnicstock_local.db`.
- La base de datos no se sincroniza con la nube.
- `compileOptions` permanece en Java 17 para el bytecode Android; esto NO cambia el JDK 25 usado para ejecutar Gradle.
- No se declara una compilación verificada en este entorno: la compilación final debe comprobarse en Android Studio con el SDK Android instalado.
