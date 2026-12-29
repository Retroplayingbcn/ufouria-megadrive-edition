# Ufouria – Mega Drive Edition

Port no oficial de **Ufouria: The Saga** (NES) para **Mega Drive / Genesis**. Se distribuye como parche: **no incluye ninguna ROM**, necesitas tus propias copias.

**[⬇ Descargar la v1.0](https://github.com/Retroplayingbcn/ufouria-megadrive-edition/releases/tag/v1.0)** · [Artículo en la web](https://www.retroplayingbcn.es/2026/12/ufouria-mega-drive-port-castellano.html) · [Vídeo](https://youtu.be/P43AG4yGhZM) · [English](#english)

[![Vídeo de Ufouria en Mega Drive](https://img.youtube.com/vi/P43AG4yGhZM/hqdefault.jpg)](https://youtu.be/P43AG4yGhZM)

## Características

- El programa original, traducido al procesador de la Mega Drive: no es un emulador.
- Pantalla de 320 píxeles de ancho (256 en NES).
- Fondos lejanos con scroll parallax en las zonas de exterior.
- Castellano e inglés.
- Tres partidas guardadas en el cartucho (SRAM), además de las contraseñas originales.
- Selector de personajes: los de Ufouria o los de Hebereke, la versión japonesa.

## Cómo aplicar el parche

1. Descarga y descomprime `Ufouria_MD_v1.0_parche.zip`.
2. Abre `Aplicar_parche.html` con tu navegador. Funciona sin internet y no envía nada.
3. Suelta tu ROM de Ufouria y, si la tienes, la de Hebereke. Valen en `.nes` o en `.zip`, con o sin cabecera.
4. Pulsa el botón y guarda el resultado.
5. Cárgalo en un cartucho flash o en un emulador de Mega Drive.

| ROM | CRC32 con cabecera | CRC32 sin cabecera |
|---|---|---|
| Ufouria - The Saga (USA, Europe) (Wii U Virtual Console), obligatoria | `74A57C2B` | `0BF2B8B1` |
| Hebereke (Japan) (Virtual Console), opcional | `FE0BD5A1` | `37A0C0E5` |

**Las ROM de los cartuchos de NES y Famicom son distintas y no sirven.** El parche tampoco funciona con Rom Patcher JS ni con Floating IPS.

| Resultado | Tamaño | CRC32 |
|---|---|---|
| `Ufouria_MD_v1.0.bin` (con Hebereke) | 1.703.936 bytes | `C016168E` |
| `Ufouria_MD_v1.0_sin_Hebereke.bin` | 1.572.864 bytes | `A309CF88` |

Es el mismo juego. Sin Hebereke solo falta la opción de elegir personajes.

También puedes usar el script incluido (Python 3):

    python3 aplicar_parche.py ufouria.nes hebereke.nes

## Controles

| Botón | Acción |
|---|---|
| Cruceta | Moverse |
| C | Saltar, aceptar |
| B | Atacar |
| A | Menú de objetos |
| Start | Pausa |

Al encender, arriba y abajo cambian el idioma; izquierda y derecha, los personajes. En la pantalla de partidas, C juega, B vuelve y A borra.

El sitio se guarda al cruzar una puerta y al cerrar el menú de objetos estando quieto en el suelo.

## Compatibilidad

Pensado para 60 Hz. A 50 Hz el juego va un 17 % más lento, con la música y los efectos a su velocidad. Las versiones previas se probaron en una Mega Drive real; la v1.0 se ha comprobado en emulador. En algún momento muy cargado puede ralentizarse un instante.

¿Has encontrado un fallo? Abre un [issue](https://github.com/Retroplayingbcn/ufouria-megadrive-edition/issues) e indica la zona, qué estabas haciendo y si juegas en consola o en emulador.

## Créditos

Port de [Retroplayingbcn](https://www.retroplayingbcn.es), hecho con [SGDK](https://github.com/Stephane-D/SGDK).

## Aviso legal

Ufouria: The Saga y Hebereke © Sunsoft. Proyecto de aficionado, gratuito y sin ánimo de lucro, sin relación con los titulares de los derechos ni respaldo suyo. No se distribuyen ROMs: no las pidas aquí.

## English

Unofficial Mega Drive / Genesis port of **Ufouria: The Saga** (NES), released as a patch. **No ROM is included.** Playable in English and Spanish, with three save slots and, optionally, the Japanese cast from Hebereke.

1. Download and unzip `Ufouria_MD_v1.0_parche.zip`.
2. Open `Aplicar_parche.html` in your browser. It works offline and uploads nothing.
3. Drop your *Ufouria - The Saga (USA, Europe) (Wii U Virtual Console)* ROM (CRC32 `74A57C2B`) and, if you have it, your *Hebereke (Japan) (Virtual Console)* ROM (CRC32 `FE0BD5A1`) to unlock the character choice.
4. Press the button and save the result.

NES and Famicom cartridge dumps are different and will not work. Neither will Rom Patcher JS or Floating IPS. Expected output: CRC32 `C016168E` with Hebereke, `A309CF88` without it.

Controls: C jump / accept, B attack, A item menu, Start pause. On the boot screen, up/down picks the language and left/right the characters. Made for 60 Hz; at 50 Hz it runs 17 % slower, with music at its right speed.
