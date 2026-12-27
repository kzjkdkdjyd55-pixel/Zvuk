# Zvuk — primera entrega

Esta carpeta contiene la primera entrega del proyecto Zvuk basada en el repositorio de Mochy Music.

## Incluido

- Nombre visible provisional: `Zvuk`.
- Logo proporcionado integrado como icono de aplicación Android.
- Copia original del logo en `assets/zvuk/LogoZconauricularesmorados.png`.
- Atribución a Mochy Music y conservación de la licencia GPL-3.0.
- Documentación inicial de la relación entre Zvuk y Mochy.
- Código fuente y módulos del proyecto base para continuar el desarrollo.

## Pendiente

- Confirmar el diseño final del icono adaptativo en un dispositivo Android.
- Integrar el logo en pantallas internas cuando se defina el diseño final.
- Definir el `applicationId` final antes de una versión instalable pública.
- Configurar Android SDK/NDK para ejecutar la compilación.
- Implementar por etapas las Jams online, backend social, temas compartibles e IA.

## Compilación

La auditoría inicial no pudo compilar el proyecto porque el entorno de trabajo no tenía configurado el Android SDK. En Android Studio debe configurarse el SDK y el NDK requeridos por `app/build.gradle.kts` antes de ejecutar:

```bash
./gradlew :app:compileArm64FossDebugKotlin
```

No se incluye ninguna clave, contraseña, token ni archivo `local.properties`.
