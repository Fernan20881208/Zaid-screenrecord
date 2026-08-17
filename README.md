# Zaid Surface Bridge

Proyecto Android 16/arm64 para sustituir **solo la fuente de video de pantalla** de PRISM Live.
PRISM conserva su `MediaCodec`, bitrate, FPS, audio, RTMP, UI, overlays, filtros y reconexión. En
Fase 1, su `MediaProjection` sigue existiendo únicamente para entregar a PRISM un
`VirtualDisplay` válido respaldado por una Surface dummy drenada.

> Estado honesto: el código y la automatización de build cubren las Etapas A–E, pero la validación
> final en el POCO X6 Pro debe hacerse en el dispositivo. El modo instalado es `observe`; el
> proyecto no activa `hijack`, no instala reglas SELinux especulativas y no implementa todavía la
> Fase 2 ni TikTok.

## Ruta implementada

```mermaid
flowchart TB
    P["PRISM MediaCodec"] --> S["Surface real del encoder"]
    H["Hook LSPosed"] -->|"Surface Parcelable / Binder"| B["daemon root"]
    B --> D["DisplayControl: SF virtual display"]
    B --> M["IWindowManager.mirrorDisplay(0)"]
    D --> T["SurfaceControl.Transaction"]
    M --> T
    T --> S
    MP["MediaProjection de compatibilidad"] --> V["VirtualDisplay dummy"]
    V --> I["ImageReader 64×64 drenada"]
```

No hay H.264 intermedio, FFmpeg, bitmap por frame, `screencap`, copia completa por CPU ni una
serialización propia de `Surface`.

## Decisión técnica importante

El proceso privilegiado es una combinación de:

- `zaid-sf-bridge`: launcher/CLI ELF arm64 construido con NDK y enlazado con libc++ estática.
- `app_process` root: daemon Java cargado junto con el `services.jar` **del mismo framework que está
  ejecutando la GSI**.
- Binder crudo versionado: el hook usa `Surface.writeToParcel(..., 0)` y el daemon usa
  `Surface.CREATOR.createFromParcel`. El parcel contiene los handles Binder/BufferQueue; no píxeles.
- Backend predeterminado `surfaceflinger`: `DisplayControl.createVirtualDisplay`,
  `IWindowManager.mirrorDisplay`, `Transaction.setDisplaySurface`, `setDisplayProjection`,
  `setDisplayLayerStack` y `setLayerStack`.

Esta elección evita enlazar el daemon distribuible contra el ABI privado y cambiante de `libgui`
de otra build. Sigue usando las APIs reales de SurfaceFlinger de Android 16 y mantiene todos los
objetos privados dentro del framework instalado. Hay un backend `displaymanager` de compatibilidad
que usa el System API root/shell de Android 16 para crear un espejo directo por `displayId`; tampoco
usa MediaProjection. El backend activo siempre aparece en `status`.

## Componentes

| Ruta | Función |
|---|---|
| `lsposed/` | APK LSPosed, UI mínima, allowlist y hooks de todas las sobrecargas |
| `bridge/` | daemon Binder root y backends SurfaceFlinger/DisplayManager |
| `native/launcher/` | ELF arm64, CLI y arranque seguro de `app_process` |
| `native/platform/` | implementación C++/Soong opcional para compilar dentro del árbol AOSP exacto |
| `shared/protocol/` | orden exacto del protocolo Binder y AIDL documental |
| `magisk/` | módulo systemless, configuración segura y fixes Codec2 confirmados |
| `scripts/` | build, empaquetado, diagnóstico, pruebas por etapas y rollback |
| `.github/workflows/build.yml` | APK, binario arm64, ZIP Magisk y paquete final |

## Hooks de Etapa A

Dentro del scope `com.prism.live`, `hookAllMethods` cubre todas las implementaciones declaradas de
`MediaProjection.createVirtualDisplay`, incluidas:

- `String, width, height, densityDpi, flags, Surface, Callback, Handler`;
- la variante interna que agrega el parámetro `secure`;
- la variante Android 16 que recibe `VirtualDisplayConfig.Builder`.

Cada llamada registra clase, método, firma completa, nombre, W/H/DPI, flags hexadecimales,
`Surface`, validez, PID, TID, hilo y stack trace Java completo. También se gestionan:

- `VirtualDisplay.release()` → detach y liberación de la dummy;
- `VirtualDisplay.setSurface()` → reemplazo atómico del producer real;
- `VirtualDisplay.resize()` → nueva proyección conservando aspect ratio;
- `MediaProjection.stop()` → cierre de todas las sesiones asociadas;
- excepción o daemon no disponible → fallback automático a MediaProjection con la Surface real.
- muerte del daemon → Binder death callback vuelve a conectar la Surface real al VirtualDisplay;
- crash/force-stop de PRISM → death token libera mirror, display token y referencias Surface en root.

La dummy es una `ImageReader` RGBA de máximo 64×64 con `acquireLatestImage()` continuo. Así el
BufferQueue no se llena y la composición dummy tiene un costo pequeño.

## Modos

| Modo | Comportamiento |
|---|---|
| `disabled` | El módulo sale antes de instalar hooks |
| `observe` | Solo registra; no toca Surface ni Binder |
| `transport` | Envía/reconstruye/libera la Surface por Binder, sin mirror ni hijack |
| `hijack` | Conecta el mirror a la Surface real y entrega la dummy a MediaProjection |

Cambiar modo:

```sh
su -c 'zaid-sf-bridge mode observe'
su -c 'zaid-sf-bridge mode transport'
su -c 'zaid-sf-bridge mode hijack'
su -c 'zaid-sf-bridge mode disabled'
```

Después de cambiarlo, fuerza el cierre de PRISM para que LSPosed recargue la configuración:

```sh
su -c 'am force-stop com.prism.live'
```

## Build

Requisitos locales:

- JDK 17;
- Gradle 8.13;
- Android SDK Platform 36 y Build Tools 36.0.0;
- NDK `27.2.12479018`;
- CMake 3.22.1 y Ninja.

```sh
export ANDROID_SDK_ROOT=/ruta/al/Android/Sdk
chmod +x scripts/*.sh
scripts/build-local.sh
```

Salidas:

```text
release/Zaid-Surface-Bridge-LSPosed-v1.0.0.apk
release/zaid-sf-bridge-arm64
release/Zaid-Surface-Bridge-Magisk-v1.0.0.zip
release/Zaid-Surface-Bridge-v1.0.0-release.zip
```

GitHub Actions instala las versiones exactas, compila los dos APK, compila el launcher arm64,
construye el ZIP Magisk y publica cuatro artifacts descargables.

## Instalación exacta

1. Copia `Zaid-Surface-Bridge-Magisk-v1.0.0.zip` y el APK al teléfono.
2. Instala el ZIP desde Magisk y reinicia.
3. Instala `Zaid-Surface-Bridge-LSPosed-v1.0.0.apk`.
4. En LSPosed habilita el módulo y selecciona **únicamente** `com.prism.live` como scope.
5. Fuerza el cierre de PRISM o reinicia una segunda vez.
6. Confirma el estado seguro:

```sh
su -c 'zaid-sf-bridge status'
```

Debe mostrar `mode: observe`, `daemon running: yes`, `mirror active: no`.

Las propiedades confirmadas del dispositivo se conservan en `magisk/system.prop` y se reafirman en
`service.sh`:

```properties
debug.stagefright.ccodec=2
debug.stagefright.c2inputsurface=-1
```

## Pruebas obligatorias por etapa

### Etapa A — observe

```sh
su -c '/data/adb/modules/zaid_surface_bridge/scripts/test.sh stage-a'
```

Abre PRISM e inicia captura de pantalla. Después:

```sh
su -c 'zaid-sf-bridge log 200'
```

No avances hasta ver `createVirtualDisplay`, dimensiones, flags, Surface válida y stack trace. El
video todavía debe venir de MediaProjection.

### Etapa B — transporte Binder aislado

```sh
su -c '/data/adb/modules/zaid_surface_bridge/scripts/test.sh stage-b'
```

Abre PRISM e inicia captura una vez. Comprueba:

```sh
su -c 'zaid-sf-bridge status'
```

Resultado esperado: `received Surface: yes`, `mirror active: no`, y en log
`Surface Binder probe valid=true`. MediaProjection conserva la Surface real durante esta prueba.

### Etapa C — baseline SurfaceFlinger

El helper `zaid-capture` del módulo v0.2 se conserva. En este dispositivo la prueba ya está
confirmada, por lo que no es necesario repetirla. Si se quiere verificar tras cambiar de GSI:

```sh
su -c 'zaid-capture test-safe 10'
```

### Etapas D y E — Surface real + VirtualDisplay dummy

```sh
su -c '/data/adb/modules/zaid_surface_bridge/scripts/test.sh stage-d'
```

Abre PRISM e inicia captura. En otra terminal:

```sh
su -c 'zaid-sf-bridge status'
su -c 'zaid-sf-bridge log 250'
```

Estado esperado:

```text
active backend: surfaceflinger
received Surface: yes
mirror active: yes
virtual display token: <BinderProxy/...>
width: 720
height: 1280
last error: none
```

Si aparece `active backend: displaymanager`, el fallback evitó el cierre pero el backend directo
falló. Conserva los logs; no lo declares éxito de la ruta exacta hasta corregir la causa.

### Etapa F — streaming y rotación

Con `hijack` activo, inicia un stream privado de prueba y verifica audio, overlays, filtros, bitrate,
FPS, reconexión y RTMP de PRISM. Rota el teléfono varias veces. `status` debe actualizar `rotation`
entre 0–3; la proyección se recalcula cada 250 ms con `fit-center` y coordenadas pares para evitar
corte o imagen partida.

## Estado y logs

```sh
su -c 'zaid-sf-bridge status'
su -c 'zaid-sf-bridge log'
su -c 'zaid-sf-bridge log 500'
su -c 'zaid-sf-bridge stop'
su -c 'zaid-sf-bridge start'
```

Archivos:

```text
/data/local/tmp/zaid-surface-bridge/bridge.log
/data/local/tmp/zaid-surface-bridge/hook.log
/data/local/tmp/zaid-surface-bridge/state.txt
```

Configuración persistente:

```text
/data/adb/modules/zaid_surface_bridge/config/bridge.conf
```

El allowlist inicial es solo `com.prism.live`. El CLI permite cambiarlo, pero TikTok no debe
añadirse hasta cerrar las pruebas de PRISM:

```sh
su -c 'zaid-sf-bridge packages com.prism.live'
```

## SELinux: no adivinar reglas

El ZIP no contiene un `sepolicy.rule` activo. En una GSI Android 16 sobre vendor antiguo pueden
aparecer denegaciones diferentes para `add_service`, `find`, `call`, WindowManager o SurfaceFlinger.
Antes de escribir una regla, reproduce Etapa B y ejecuta:

```sh
su -c '/data/adb/modules/zaid_surface_bridge/scripts/diagnostics.sh'
```

El script devuelve un `.tar.gz` bajo `/data/local/tmp/zaid-surface-bridge/` con AVCs, contexts,
Service Manager, displays y logs. Una política posterior debe usar **exactamente** los
`scontext/tcontext/tclass/permissions` observados. No se debe habilitar permissive global ni dar a
`untrusted_app` acceso genérico a SurfaceFlinger.

## Rollback y recuperación

Rollback normal:

```sh
su -c '/data/adb/modules/zaid_surface_bridge/scripts/rollback.sh'
reboot
```

Esto pone `disabled`, detiene el daemon, fuerza el cierre de PRISM y crea:

```text
/data/adb/modules/zaid_surface_bridge/disable
```

Para reactivar:

```sh
su -c 'rm /data/adb/modules/zaid_surface_bridge/disable'
reboot
```

Si Android no inicia, crea el mismo archivo `disable` desde recovery/ADB. El módulo no modifica
`/system`, SurfaceFlinger, libc, libgui ni vendor físicamente.

## Límites actuales

- La Fase 1 necesita validación real en `duchamp`; ningún build host puede confirmar el producer del
  encoder concreto de una versión de PRISM.
- `transport` y `hijack` pueden quedar bloqueados por SELinux hasta obtener los AVC exactos.
- Las APIs internas pueden cambiar entre la build AOSP del framework y un fork GSI. Por eso hay
  logging de firma/error y fallback explícito.
- Fase 2 (interceptar el wrapper interno de PRISM y eliminar token/diálogo MediaProjection) está
  deliberadamente fuera de esta entrega.
- TikTok está deliberadamente fuera del scope y allowlist inicial.

## Referencias de implementación

- [AOSP screenrecord: encoder Surface, mirrorDisplay y transacciones](https://android.googlesource.com/platform/frameworks/av/+/master/cmds/screenrecord/screenrecord.cpp)
- [AOSP SurfaceComposerClient: create/destroy/mirror display](https://android.googlesource.com/platform/frameworks/native/+/master/libs/gui/SurfaceComposerClient.cpp)
- [AOSP MediaProjection.java: sobrecargas Android actuales](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/media/java/android/media/projection/MediaProjection.java)
- [AOSP IWindowManager.aidl: mirrorDisplay](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/core/java/android/view/IWindowManager.aidl)
- [AOSP DisplayControl: creación directa en SurfaceFlinger](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/services/core/java/com/android/server/display/DisplayControl.java)
- [Android NDK: ANativeWindow/Surface como producer y parcel Binder](https://developer.android.com/ndk/reference/group/a-native-window)
