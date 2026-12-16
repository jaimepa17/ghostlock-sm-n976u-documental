---
title: GhostLock SM-N976U - Documentacion
---

# GhostLock SM-N976U - Documentacion de investigacion

Documentacion **solo documental** de una investigacion personal de seguridad
sobre un Samsung Galaxy Note10+ 5G (SM-N976U, Android 12, kernel 4.14.190)
propio, usando CVE-2026-43499 (GhostLock) como punto de partida.

> Este repositorio **no contiene ni distribuye el exploit**, codigo de ataque,
> offsets, direcciones de kernel, binarios ni material replicable. Es un diario
> de ingenieria, arquitectura y resultados a alto nivel.

## Contenido

- [Bitácora de fases](docs/bitacora-fases.html)
- [Arquitectura](docs/arquitectura.html)
- [Resultados y límites](docs/resultados.html)
- [Seguridad y ética](docs/seguridad-y-etica.html)
- [Lecciones aprendidas](docs/lecciones-aprendidas.html)

## Resumen

- App gestora visual en el propio teléfono con allowlist por UID, estado del
  daemon, logs y prueba de `su`.
- Auto-root en arranque limpio Enforcing, sin PC, ADB ni Shizuku.
- `su -c id` -> `uid=0(root)` desde otras apps y Termux; allowlist persistente.
- SELinux vuelve a modo **Enforcing** automáticamente tras el root (con un
  dominio root permisivo en esta fase).
- Root temporal (RAM); un reinicio lo limpia y la app lo re-aplica sola.

Estado: documentacion publica v1.
Sitio: https://jaimepa17.github.io/ghostlock-sm-n976u-documental/
