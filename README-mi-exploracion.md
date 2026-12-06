# Bitwarden Android — Exploración

## Objetivo
Explorar `bitwarden/android` (la app nativa de Bitwarden en Kotlin/Compose) para ver si se puede compilar un APK propio.

## Estado (2026-09-18)

- Clonado shallow en `/home/botxtrem/projects/bitwarden-android-explore` (rama `main`).
- Stack: Kotlin `2.4.20`, AGP `9.4.0`, Gradle `9.7.1` (wrapper), `minSdk 29`, `compileSdk/targetSdk 37`, `jvmTarget 21`. Monorepo con 10 módulos (`app`, `authenticator`, `core`, `data`, `ui`, `network`, `cxf`, `annotation`, `authenticatorbridge`, `testharness`).
- Build types: `debug` (firma `../keystores/debug.keystore`, `applicationIdSuffix=.dev`), `beta`, `release`. Flavors: `standard` (usa Firebase/Google) y `fdroid` (sin Firebase, el build limpio).

## Herramientas en la máquina
- Gradle wrapper 9.7.1 descarga y corre OK con **JDK 25** (`/usr/lib/jvm/java-25-openjdk-amd64`). No hace falta JDK 21 aparentemente.
- Android SDK en `/home/botxtrem/tools/sdk`: platforms hasta `android-36`, build-tools `34.0.0`/`36.0.0`. `android-37` (compileSdk) NO está disponible en el sdkmanager local ni en lista pública → AGP debería auto-descargarla si se resuelve el resto.
- sdkmanager: `cmdline-tools/latest` v12.0.

## Intento de build
`./gradlew :app:assembleFdroidDebug` — compila 102 tareas de módulos y **falla resolviendo dependencias**:

```
Could not get 'https://maven.pkg.github.com/bitwarden/sdk/.../sdk-android-3.0.0-8826-20e5595c.pom'. Received status code 401 from server: Unauthorized
```

**Causa**: `com.bitwarden:sdk-android` se publica en el repo GitHub Packages privado `https://maven.pkg.github.com/bitwarden/sdk` y requiere credenciales:
- En `settings.gradle.kts` se lee `userProperties["gitHubToken"]` o `env GITHUB_TOKEN`.
- Scope del token necesaria: `read:packages` (ver `docs/TROUBLESHOOTING.md`).

Alternativa documentada: `user.properties` con `localSdk=true` sustituye la dependencia por `com.bitwarden:sdk-android:LOCAL` desde `mavenLocal()` — implica compilar el SDK aparte (`bitwarden/sdk`, Rust-based, aún más complejo).

## Pasos futuros (si hay token)
1. Crear `user.properties` en la raíz del repo: `gitHubToken=<PAT>` (con al menos `read:packages`).
2. Instalar `platforms;android-37` (o dejar que AGP la auto-descargue).
3. `./gradlew :app:assembleFdroidDebug` → APK de salida `app/build/outputs/apk/fdroidDebug/...-fdroid-debug.apk` (firmado con el `debug.keystore` incluido).
4. Rebranding post-build: cambiar `applicationId` (`com.x8bit.bitwarden`), `ApplicationTitle`/label y namespace en `app/build.gradle.kts` y `settings.gradle.kts`.

## Comandos útiles
```bash
export JAVA_HOME=/usr/lib/jvm/java-25-openjdk-amd64
export ANDROID_HOME=/home/botxtrem/tools/sdk
cd ~/projects/bitwarden-android-explore
./gradlew :app:assembleFdroidDebug
```

## Referencias
- Repo oficial legacy en C#/.NET MAUI: `bitwarden/mobile` → `~/projects/bitwarden-mobile-explore` (no usado; Bitwarden recomienda `bitwarden/android`).
- Docs: `docs/TROUBLESHOOTING.md`, `docs/getting-started/*`.