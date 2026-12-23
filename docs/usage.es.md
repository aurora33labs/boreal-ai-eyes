# Boreal a detalle

<p align="center"><a href="usage.md">English</a> · <b>Español</b></p>

Qué entrega Boreal, todas las formas de usar el comando y cómo desarrollarlo. Para instalarlo, ve el [README](../README.es.md).

## Cómo funciona

```
URL ─► yt-dlp ─┬─► subtítulos (manuales o automáticos) ───────────┐
               ├─► audio ─► Whisper local (si no hay subtítulos) ─┤─► transcript.md
               └─► video ─► ffmpeg (cambios de escena) ─► frames/*.jpg + frames.md
                                                       │
                              tu IA lee todo ─► responde / resume / revisa
```

Quien ve el video es tu IA: Boreal solo prepara el material. Usa los subtítulos del sitio cuando existen, y Whisper en tu computadora cuando no. La salida va a `~/boreal-data/<id>/` (cámbiala con `BOREAL_DIR`): `index.md`, `transcript.md`, `frames.md`, `frames/`, `activity.md` y `focus.md`.

- **Dónde poner atención:** `activity.md` es un mapa segundo a segundo de cuánto se mueve la imagen y qué se oye (voz, música, silencio), más las frases donde el autor señala la pantalla ("como pueden ver"). Los 3 momentos más intensos se extraen a 4 fps como **hojas de contacto** (cuadrículas de 4x3 con su tiempo) que la IA abre para ver el movimiento.
- **Storyboard y tramos:** Boreal arma un **storyboard** del video completo (unos 100 cuadros en hojas de 5x4) que la IA mira primero para distinguir una lección de un b-roll, un recorte de noticias o una venta. También descarta los cuadros vacíos de los fundidos.
- **Caché:** el video (720p, AV1 si existe) y el audio se guardan en `<id>/media/` hasta que pasan 15 días sin usarse (`BOREAL_CACHE_DAYS`). `--no-cache` los borra al terminar.

## Usarlo tú directamente

```bash
boreal look URL                               # transcripción + fotogramas
boreal look URL --no-frames                   # solo transcripción (rápido)
boreal look URL --max-frames 60 --interval 15 # tutoriales con mucho código en pantalla
boreal look URL --whisper                     # ignora los subtítulos del sitio
boreal look URL --focus 1:20-1:35             # cuadros densos + hojas de contacto de un tramo
boreal look URL --burst 0:12-0:16             # cuadros sueltos a resolución completa (detalle fino)
boreal look ~/renders/mi-video.mp4            # un archivo local
boreal look -h                                # todas las opciones
```

`boreal ver` es lo mismo que `boreal look`. `--cookies ARCHIVO` usa otro archivo de cookies y `--no-cookies` ninguno.

## Para desarrolladores

```bash
git clone https://github.com/aurora33labs/boreal-ai-eyes.git && cd boreal-ai-eyes
./install.sh
```

Corre `boreal setup`, deja `boreal` en `~/.local/bin` y enlaza la skill en `${CLAUDE_CONFIG_DIR:-~/.claude}/skills`. Funciona con el `python3` del sistema, sin instalar nada más. No instales también el plugin en ese equipo, o la skill aparece dos veces.

**Avanzado:** para tener Boreal en un server de casa y usarlo desde tus otros equipos por Tailscale, ve [docs/server.es.md](server.es.md).
