SuperCross 3D (EVO v1.2.2) for the Atari Jaguar, Stock (1993)
2026-12-30

ENGLISH

You need your own copy of the original 1995 cartridge, a 2 MB ROM.

1. Open index.html in a browser and select the original ROM.
2. Click "Patch and download". The page checks both ROMs and saves
   the new one, of 6 MB. It also works without a connection.
   You can also apply supercross_3d_evo_stock.bps with Floating IPS.

What changes
- Races run at about 18 to 19 frames per second (up to 20 in practice and open
  stretches). The 1995 cartridge gives 8 to 9.
- Keypad 1, on the track: redesigned first person view or view from behind.
- Lap, lap time, best lap and speed on the screen.
- HANDLING in OPTIONS: ORIGINAL keeps the 1995 rules; EASY has calmer
  steering and fewer falls. Inside corners forgive a little more in both.
- New drawings of the rider and the bike.
- An engine that follows the revs, and sounds for landings, skids and
  the crowd.
- New music in the title and the main menu, the 1995 logo restored, and
  a demo race with more riders.
- Menus with sounds. B or C choose, A goes back. TITLE SCREEN in the
  pause menu leaves the race.

New in v1.2.2
- Full Skunkboard and GameDrive real-hardware compatibility: moved all 6,165
  bytes of patch routines out of the 8 KB cartridge header area ($040C..$1FFF
  is now 100% empty $FF) so Skunkboard's BIOS area ($800000..$801FFF, skipped
  by jcp) is never touched. On Skunkboard, flash as a 6 MB ROM with:
  jcp -f -6 "SuperCross 3D (EVO v1.2.2).j64"
- Keeps the v1.2.1 official 10-block Atari RSA-519 + MD5 boot header
  ($0000..$028A) so real consoles with GameDrive pass the retail Boot ROM
  check at the Atari logo instead of hitting the red screen.
- Includes everything from v1.2: faster rendering in dense packs (~+0.9 to
  +1.3 fps with rivals on screen) and the redesigned first person view
  (sculpted MX handlebar/gloves/arms/fender, lower eye height, instant
  14-degree banked horizon with diagonal sky, 32-degree leaning bars, and live
  terrain suspension bounce).
  To update from v1.0, v1.1, v1.2 or v1.2.1, patch the original ROM again.

Where it was tested
- Played on MiSTer FPGA and run in BigPEmu 1.221 and JagLab.
- Boot header verified against the retail 1993 Atari Jaguar Boot ROM and
  verified with $0000..$03FF and $040C..$1FFF wiped (Skunkboard BIOS layout,
  zero reads in $80040C..$801FFF); not yet tested on a physical 1993 console,
  GameDrive or Skunkboard by the author.
- PAL (50 Hz) was only checked in an emulator.
- The speed was counted on MiSTer FPGA captures of v1.2 in San Jose and
  Tampa: about 18 to 19 frames per second in races (80 to 85% of frames at
  20 fps, up to 20 in practice; single seconds 13 to 20).

ESPAÑOL

Necesitas tu propia copia del cartucho original de 1995, una ROM de 2 MB.

1. Abre index.html en un navegador y elige la ROM original.
2. Pulsa "Parchear y descargar". La página comprueba las dos ROM y guarda
   la nueva, de 6 MB. También funciona sin conexión.
   También puedes aplicar supercross_3d_evo_stock.bps con Floating IPS.

Qué cambia
- Las carreras van a unos 18 a 19 cuadros por segundo (hasta 20 en práctica y
  tramos despejados). El cartucho de 1995 da entre 8 y 9.
- Tecla 1 del teclado numérico, en la pista: vista en primera persona
  rediseñada o vista desde atrás.
- Vuelta, tiempo, mejor vuelta y velocidad en pantalla.
- HANDLING, en OPTIONS: ORIGINAL conserva las reglas de 1995; EASY tiene un
  giro más suave y menos caídas. En los dos, las esquinas interiores
  perdonan un poco más.
- Dibujos nuevos del piloto y la moto.
- Un motor que sigue las revoluciones, y sonidos para los aterrizajes, los
  derrapes y el público.
- Música nueva en la presentación y el menú principal, el logo de 1995
  restaurado y una carrera de demostración con más pilotos.
- Menús con sonidos. B o C eligen, A vuelve. TITLE SCREEN, en el menú de
  pausa, deja la carrera.

Nuevo en la v1.2.2
- Compatibilidad completa en hardware real para Skunkboard y GameDrive: se
  movieron los 6.165 bytes de código del parche fuera del área de cabecera de
  8 KB ($040C..$1FFF queda 100 % en $FF) para no interferir con la BIOS de
  Skunkboard ($800000..$801FFF, omitida por jcp). En Skunkboard, flashear en
  modo 6 MB con: jcp -f -6 "SuperCross 3D (EVO v1.2.2).j64"
- Mantiene la cabecera oficial Atari RSA-519 + MD5 de 10 bloques de la v1.2.1
  ($0000..$028A) para que las Atari Jaguar reales con GameDrive superen la
  verificación del Boot ROM en el logo de Atari sin pantalla roja.
- Incluye todo lo de la v1.2: más rendimiento en pelotón (+0,9 a +1,3 fps con
  rivales) y vista en primera persona rediseñada (nuevo manubrio, guantes,
  brazos y guardabarros, altura más natural, inclinación inmediata con cielo
  diagonal y respuesta dinámica de suspensión al terreno).
  Para actualizar desde v1.0, v1.1, v1.2 o v1.2.1, aplica el parche otra vez a la ROM original.

Dónde se probó
- Jugado en MiSTer FPGA y ejecutado en BigPEmu 1.221 y JagLab.
- Cabecera de arranque verificada contra el Boot ROM retail de 1993 y con
  $0000..$03FF y $040C..$1FFF sobrescritos (simulación de BIOS de Skunkboard,
  cero lecturas en $80040C..$801FFF); aún no probada por el autor en consola
  física, GameDrive ni Skunkboard.
- PAL (50 Hz) solo se revisó en un emulador.
- La velocidad se contó en capturas de MiSTer FPGA de la v1.2 en San José y
  Tampa: unos 18 a 19 cuadros por segundo en carrera (80 a 85 % de los
  cuadros a 20 fps, hasta 20 en práctica; segundos sueltos de 13 a 20).

FILES / ARCHIVOS

Original   SuperCross 3D (World).j64
CRC32      EC22F572
SHA-256    c1f1d5e140cb39687ebdd575c701269fbe7d28b0ad4cf3445d239a64cab2f27c

New/Nueva  SuperCross 3D (EVO v1.2.2).j64
CRC32      B0BFFE00
SHA-256    7068546436bc3869382e47d9c04dae608b87131ad03b6379ae393b718931c7ef

CREDITS / CRÉDITOS

Patch: Jano, 2026. Title music: Jano, made with Google Lyria (Gemini).
The logo was restored from the 1995 one with Google Gemini.

Parche: Jano, 2026. Música de la presentación: Jano, hecha con Google
Lyria (Gemini). El logo se restauró a partir del de 1995 con Google Gemini.

NOTICE / AVISO

This download has no ROM. The patch carries new code, drawings, sounds and
music, plus the logo and the title's track textures reworked from the
game's own. Unofficial work, not affiliated with Atari or with the authors
of the game.

Esta descarga no contiene ninguna ROM. El parche lleva código, dibujos,
sonidos y música nuevos, además del logo y las texturas de la pista de la
presentación, rehechos a partir de los del juego. Trabajo no oficial, sin
relación con Atari ni con los autores del juego.
