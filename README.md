# Mi TV Box — app Android TV original

Esqueleto propio de una app de TV box (IPTV / VOD) para Android TV, en Kotlin.
Reproduce streams HLS (`.m3u8`), DASH y progresivo (`.mp4`) con **Media3 / ExoPlayer**
y usa **Leanback** para la navegación con control remoto.

No contiene código, servidores ni contenido de ninguna otra app. Trae tres
streams de prueba públicos y legales (Apple, Mux, Blender) para que arranque
sin configurar nada.

## Qué incluye

- `MainActivity` + `MainFragment`: rejilla estilo Android TV, una fila por categoría.
- `CardPresenter`: tarjetas de canal navegables con el D-pad.
- `PlaybackActivity`: reproductor Media3 (detecta HLS vs. progresivo).
- `ChannelRepository`: lista de ejemplo integrada o carga remota desde tu propio JSON.
- `Channel`: modelo de datos.

## Cómo compilarlo

1. Abre la carpeta en **Android Studio** (Hedgehog o superior). Al abrirla,
   Android Studio genera el `gradlew` y descarga Gradle 8.9 automáticamente.
2. Deja que sincronice Gradle.
3. Conecta un Android TV / TV box por ADB (o usa un emulador de Android TV) y
   pulsa **Run**.

Desde terminal, una vez Android Studio haya generado el wrapper:

```bash
./gradlew assembleDebug
# APK en app/build/outputs/apk/debug/app-debug.apk
```

## Compilar la APK en la nube (sin instalar nada)

Si no quieres instalar Android Studio, GitHub compila la APK por ti:

1. Crea una cuenta gratis en https://github.com y un repositorio nuevo (vacío).
2. Sube todos estos archivos al repositorio (botón **Add file → Upload files**,
   arrastra el contenido de la carpeta, o usa `git push`).
3. Ve a la pestaña **Actions** del repo. El flujo "Build APK" arranca solo;
   si no, pulsa **Run workflow**.
4. Cuando termine (unos minutos, sale un ✓ verde), entra en esa ejecución y
   descarga el artefacto **MiTvBox-debug-apk**. Dentro está `app-debug.apk`.

Esa APK ya viene firmada con la clave de depuración, lista para instalar.

## Cómo poner tus propios canales

Edita `ChannelRepository.kt`:

- **Opción rápida:** añade objetos `Channel(...)` a `sampleChannels`.
- **Opción recomendada:** aloja un JSON con tu lista y pon su URL en
  `REMOTE_PLAYLIST_URL`. Formato:

```json
[
  {
    "id": "c1",
    "title": "Mi canal",
    "category": "Noticias",
    "streamUrl": "https://ejemplo.com/stream.m3u8",
    "logoUrl": "https://ejemplo.com/logo.png",
    "description": "Descripción opcional"
  }
]
```

## Importante

Usa solo contenido que tengas derecho a distribuir: tu propio IPTV, canales de
libre acceso o contenido propio. Esta app es un punto de partida limpio, no una
copia de ninguna app existente.
