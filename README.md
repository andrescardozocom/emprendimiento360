# Emprendimiento360

Estudio local de animación y edición de video para Codex y Claude Code. Describes una historia en español y tu asistente la convierte en un video animado en uno de sus 30 estilos, o le das un video que ya grabaste y le pone subtítulos, efectos, sonidos, transiciones y elementos visuales para hacerlo más entretenido. Todo se genera en tu equipo con Remotion y FFmpeg. No necesita servidor, activación ni claves de IA. La narración con ElevenLabs es opcional y usa tu propia cuenta.

## Instalar con el código

1. Instala Node.js 22 o posterior y Google Chrome.
2. Abre Codex o Claude Code en una carpeta vacía donde quieras trabajar.
3. Copia el contenido completo de [CODIGO-INSTALACION.txt](CODIGO-INSTALACION.txt) y pégalo en el chat.

El asistente comprueba los requisitos, descarga el paquete desde la [última versión](https://github.com/andrescardozocom/emprendimiento360/releases/latest), verifica su huella SHA-256, lo instala y empieza a guiarte con tu idea. Cuando termine, cierra y vuelve a abrir la misma carpeta y aprueba el servidor `emprendimiento360`.

## Usar

Abre la carpeta donde lo instalaste y escribe:

> inicia Emprendimiento360

El asistente muestra el menú: crear una animación desde una idea, editar un video que ya tienes, trabajar un guion o planificar desde una narración o referencia. Al crear una animación te guía paso a paso: idea, estilo (con muestras de los 30), voz de ElevenLabs opcional, música, guion, previa y video final.

## Actualizar

Cuando escribes «inicia Emprendimiento360», el asistente comprueba si hay una versión nueva y te avisa. Para instalarla escribe:

> actualiza Emprendimiento360

Descarga la última versión de esta página, comprueba su huella SHA-256 y la instala. Tus proyectos, videos, voces y configuración se conservan. El programa anterior queda copiado en `Emprendimiento360/respaldos` y, si algo falla, se restaura solo. Para volver atrás pide «vuelve a la versión anterior de Emprendimiento360». En Windows también puedes hacer doble clic en `Actualizar Emprendimiento360.cmd`. No necesitas reinstalar ni ninguna clave de IA.

Si tienes la 1.9.1 o una anterior, la primera vez pega el código de instalación en la carpeta que contiene Emprendimiento360 (o usa el instalador de Windows). Detecta tu instalación y la actualiza conservando tus datos. Desde la 1.10 basta con la frase.

## Música de fondo

Incluye 36 canciones libres de derechos (CC0, de FreePD) en 8 ambientes: alegre, motivador, corporativo, tranquilo, tensión, épico, divertido y energía. Si pides música, el estudio la ajusta al largo del video y la baja sola cuando habla la voz. Puedes usarla en videos comerciales sin dar crédito.

## Editar un video que ya tienes

Elige la opción 2 y da la ruta del video. El asistente lo mira, lo transcribe en tu equipo y te propone la edición: subtítulos que resaltan cada palabra, texto gancho, zooms, flechas, emojis, check, confeti, transiciones, efectos de sonido, cortes de silencios y formato vertical. Ves una previa de 3 segundos antes del video completo. El original no se modifica. La primera transcripción descarga whisper.cpp y su modelo, unos 500 MB.

## Instalador para Windows

Descarga `Emprendimiento360-Setup-v1.10.exe` de la [versión 1.10](https://github.com/andrescardozocom/emprendimiento360/releases/tag/v1.10), elige Codex, Claude Code o ambos y la carpeta de trabajo. Si eliges una carpeta con una instalación anterior, la actualiza conservando tus datos. Es un ejecutable sin firma digital: comprueba su SHA-256 con el archivo `.sha256` de la versión.

## Instalación manual

Descarga `Emprendimiento360-v1.10.zip` de la [versión 1.10](https://github.com/andrescardozocom/emprendimiento360/releases/tag/v1.10), extráelo y ejecuta `node Emprendimiento360/instalar.cjs claude`, `codex` o `ambos` desde esa carpeta.

## Requisitos y licencias

Windows x64 incluye FFmpeg. En otros sistemas instala FFmpeg con libx264 y libass. La primera instalación descarga dependencias de npm. Remotion es gratuito para personas y empresas de hasta 3 personas; las empresas más grandes necesitan una [licencia de Remotion](https://www.remotion.dev/license). Consulta [LICENCIAS.md](LICENCIAS.md).
