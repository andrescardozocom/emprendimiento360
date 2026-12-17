# Emprendimiento360

Estudio local de animación para Codex y Claude Code. Describes una historia en español, tu asistente escribe el guion y las escenas, y Emprendimiento360 genera el video vertical en tu equipo con Remotion y FFmpeg. No necesita servidor, activación ni claves de IA. La narración con ElevenLabs es opcional y usa tu propia cuenta.

## Instalar con el código

1. Instala Node.js 22 o posterior y Google Chrome.
2. Abre Codex o Claude Code en una carpeta vacía donde quieras trabajar.
3. Copia el contenido completo de [CODIGO-INSTALACION.txt](CODIGO-INSTALACION.txt) y pégalo en el chat.

El asistente comprueba los requisitos, descarga el paquete desde la [última versión](https://github.com/andrescardozocom/emprendimiento360/releases/latest), verifica su huella SHA-256, lo instala y empieza a guiarte con tu idea. Cuando termine, cierra y vuelve a abrir la misma carpeta y aprueba el servidor `emprendimiento360`.

## Usar

Abre la carpeta donde lo instalaste y escribe:

> inicia Emprendimiento360

El asistente muestra el menú: crear desde una idea, trabajar un guion, explorar los 16 estilos, continuar un proyecto o exportar.

## Instalación manual

Descarga `Emprendimiento360-v1.8.zip` de la [versión 1.8](https://github.com/andrescardozocom/emprendimiento360/releases/tag/v1.8), extráelo y ejecuta `node Emprendimiento360/instalar.cjs claude`, `codex` o `ambos` desde esa carpeta.

## Requisitos y licencias

Windows x64 incluye FFmpeg. En otros sistemas instala FFmpeg con libx264 y libass. La primera instalación descarga dependencias de npm. Remotion es gratuito para personas y empresas de hasta 3 personas; las empresas más grandes necesitan una [licencia de Remotion](https://www.remotion.dev/license). Consulta [LICENCIAS.md](LICENCIAS.md).
