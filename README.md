# pPlay PS4 — Reproductor Multimedia

Este repositorio prepara una compilación de pPlay para PS4 con el nombre visible **Reproductor Multimedia** en el menú de la consola.

## Compilación automática

En **Actions**, ejecuta el workflow **Build pPlay PS4 PKG** mediante **Run workflow**. También se ejecuta al hacer push a `main`.

El workflow:
1. Instala OpenOrbis mediante PacBrew.
2. Descarga el código de pPlay y sus submódulos.
3. Cambia `PS4_PKG_TITLE` a `Reproductor Multimedia`.
4. Compila el objetivo `app_pkg`.
5. Publica el `.pkg` como artefacto descargable de la ejecución.

**Nota de procedencia:** el código fuente se obtiene de `Cpasjuste/pplay` durante la ejecución de CI; este repositorio contiene la configuración de compilación personalizada, no una copia vendorizada del ZIP adjunto en la conversación.
