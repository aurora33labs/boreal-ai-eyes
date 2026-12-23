![Boreal: ojos para que las IA vean videos](docs/img/boreal-hero.gif)

<p align="center"><a href="README.md">English</a> · <b>Español</b></p>

<p align="center"><a href="https://ko-fi.com/aurora33"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Apóyanos en Ko-fi" height="36"></a></p>

# Boreal

Ojos para que las IA vean videos. Pega un enlace de YouTube, Instagram, TikTok, X, Vimeo o Pinterest, o dale un archivo de video, y tu IA lo puede ver: lee la transcripción, mira los fotogramas clave y ve dónde se mueve algo en pantalla. Con eso lo resume, responde tus preguntas o saca los pasos de un tutorial.

Todo corre en tu computadora. No usa APIs de pago ni pide crear cuentas.

![De un video a lo que responde tu IA: transcripción, fotogramas y mapa de movimiento](docs/img/boreal-pipeline.png)

> **Dónde funciona:** Boreal es una herramienta de línea de comandos, así que la puede usar cualquier agente de IA que corra comandos en tu computadora y abra imágenes: [Claude Code](https://claude.com/claude-code), Codex, Gemini CLI, Cursor y otros. La instalación con un prompt y la skill lista para usar están hechas y probadas para Claude Code. Las apps de chat que no corren comandos en tu computadora (claude.ai, ChatGPT o Gemini en la web, las apps del teléfono) no pueden usarla.

## Instálalo con un prompt

Pega esto en tu agente (Claude Code, Codex…) y lo instala todo, preguntándote antes de tocar tu sistema:

```text
Instálame Boreal siguiendo https://github.com/aurora33labs/boreal-ai-eyes/blob/main/INSTALL.md. Muéstrame cada comando antes de correr algo que instale paquetes del sistema.
```

El agente instala `uv`, el comando `boreal`, ffmpeg, yt-dlp y un Whisper local (más el plugin, en Claude Code), y lo prueba con un video corto. Al terminar, reinicia tu agente.

## Instálalo a mano

1. Instala [uv](https://docs.astral.sh/uv/getting-started/installation/):
   - macOS / Linux: `curl -LsSf https://astral.sh/uv/install.sh | sh`
   - Windows: `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`
2. Instala Boreal y lo que usa:
   ```bash
   uv tool install git+https://github.com/aurora33labs/boreal-ai-eyes
   boreal setup     # instala ffmpeg, yt-dlp, deno y Whisper; muestra los comandos y pregunta antes
   boreal doctor    # revisa que todo esté en su lugar
   ```
3. Enséñale a tu agente a usarlo:
   - **Claude Code:** agrega la skill.
     ```bash
     claude plugin marketplace add aurora33labs/boreal-ai-eyes
     claude plugin install boreal@boreal
     ```
   - **Otros agentes:** indícales [skills/boreal/SKILL.md](skills/boreal/SKILL.md), las instrucciones en texto para ver un video. O pídeselo directo: "corre `boreal look <enlace>`, lee el `index.md` que escribe y abre las imágenes que lista".

`boreal setup` usa winget en Windows, Homebrew en macOS y pacman, apt o dnf en Linux. Boreal está probado en Linux; en macOS y Windows la instalación está escrita pero todavía no se prueba en equipos reales. Si lo pruebas ahí, [cuéntanos cómo te fue](https://github.com/aurora33labs/boreal-ai-eyes/issues).

## Úsalo

Pega un enlace en tu agente y pide:

```text
mira https://youtu.be/VIDEO y dime cómo configura X
resume este reel en pasos: https://www.instagram.com/reel/…
revisa mi render, busca fallos: ~/renders/mi-video.mp4
```

En Claude Code la skill se carga sola cuando compartes un video; también la puedes llamar por nombre: `/boreal:boreal <enlace>`.

### Instagram

Instagram casi siempre pide una sesión iniciada. Exporta las cookies de una **cuenta secundaria** en formato Netscape a `~/.config/boreal/cookies.txt` y déjalas con `chmod 600`. Boreal usa ese archivo por su cuenta, y `boreal doctor` te dice qué sitios cubre. Los pasos están en [docs/server.es.md](docs/server.es.md#3-cookies-instagram-y-youtube-si-bloquea-la-ip).

## Cómo funciona

Boreal prepara el material y quien ve el video es tu IA. Usa los subtítulos del sitio cuando existen y Whisper, en tu computadora, cuando no. También guarda los fotogramas y marca dónde hay más movimiento.

![Lo que Boreal entrega: índice, transcripción, fotogramas, storyboard, actividad y momentos clave](docs/img/output.es.png)

También puedes usarlo tú:

```bash
boreal look URL                   # transcripción + fotogramas
boreal look URL --no-frames       # solo transcripción (rápido)
boreal look ~/renders/mi-video.mp4
```

Todas las opciones, los archivos que genera y la guía para desarrolladores: [docs/usage.es.md](docs/usage.es.md). Para tenerlo en un server de casa: [docs/server.es.md](docs/server.es.md).

## Mantenimiento

- Los sitios cambian y a veces rompen yt-dlp. Si fallan las descargas, corre `boreal setup --update`.
- Para actualizar Boreal: `uv tool upgrade boreal33`. El plugin se actualiza solo.

## Apoya el proyecto

Boreal es gratis. Si te sirve, [invítanos un café en Ko-fi](https://ko-fi.com/aurora33).

## Aviso

Descargar contenido puede ir contra los términos de servicio de YouTube, Instagram y otros sitios. Boreal está pensado para estudio personal: no redistribuyas lo descargado.

## Licencia

Copyright (C) 2026 Aurora33

Boreal es software libre: puedes redistribuirlo y modificarlo bajo los términos de la [GNU Affero General Public License v3.0](LICENSE). Si lo ofreces como servicio por red, debes publicar el código fuente de tu versión.
