# Monte de la Torre · Gestión

Aplicación para registrar ingresos y gastos con fecha, concepto, importe, nota y un ticket opcional en imagen. Muestra ingresos, gastos y balance del mes actual y los doce movimientos más recientes.

## Web

https://evaristosaa.github.io/monte-torre-gestion/

Los datos se guardan en IndexedDB en el navegador y dispositivo utilizados. El código se publica en GitHub y los movimientos se procesan localmente. No hay sincronización entre dispositivos ni autenticación de usuarios. Los movimientos se guardan sin cifrar en IndexedDB. La instantánea automática está cifrada con una clave guardada en el mismo navegador.

La exportación .mttbackup cifra los movimientos con AES-GCM de 256 bits y una clave derivada de contraseña mediante PBKDF2 SHA-256 con 250.000 iteraciones. La exportación actual no incluye imágenes de tickets. La interfaz todavía no permite importar/restaurar copias ni generar PDF. Conserve la contraseña y la copia externa.

## Desarrollo

HTML, CSS y JavaScript sin framework, IndexedDB, Web Crypto y Capacitor 7. Requiere un navegador moderno y HTTPS para las funciones criptográficas. Los tickets aceptan imágenes de hasta 12 MB y se convierten a JPEG con un máximo de 1.400 píxeles en su lado mayor.

`npm run build` copia web/ a dist/. GitHub Pages sirve web/ mediante GitHub Actions.

## Android

Se incluye la configuración de Capacitor con identificador es.montedelatorre.gestion. Para generar el proyecto y un APK se necesitan las dependencias de npm, JDK 17+ y Android SDK/Gradle.

```sh
npm install
npx cap add android
npm run build
npx cap sync android
cd android && ./gradlew assembleDebug
```

El APK se genera en android/app/build/outputs/apk/debug/app-debug.apk. Este repositorio publica la versión web y el código fuente.
