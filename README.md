# HN Supply & Service — App Android

Aplicación Android descargable (WebView a pantalla completa) de la plataforma
https://app.hnsupplyservice.com/ — sin barra de navegador, con subida de fotos
(cámara/galería), enlaces externos (WhatsApp, Maps, tel:, mailto:) fuera de la
app y botón atrás navegando el historial.

- Paquete: `com.hnsupplyservice.app`
- versionCode 1 · versionName 1.0
- Permisos: INTERNET (y CAMERA para la foto desde el selector)

## Compilar

### GitHub Actions (recomendado)
Sube esta carpeta como repositorio y ejecuta el workflow
**HN App Android** (`.github/workflows/build.yml`). Genera el artefacto
`HN-Supply-Service-APK` con `HN-Supply-Service.apk`, firmado con la clave
debug para instalación directa en Android (permitir «instalar apps desconocidas»).

### Local
Con JDK 17 y Android SDK 34:

```
gradle assembleDebug
# APK en app/build/outputs/apk/debug/app-debug.apk
```

Nota: la firma debug sirve para instalación directa/pruebas. Para Play Store
hará falta una clave de firma propia y un AAB de release.
