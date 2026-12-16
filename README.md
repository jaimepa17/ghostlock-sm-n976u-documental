# GhostLock SM-N976U - Documentacion de investigacion (Fase 4)

Documentacion **solo documental** de una investigacion personal de seguridad
sobre un Samsung Galaxy Note10+ 5G (SM-N976U, Android 12, kernel 4.14.190)
propio, usando CVE-2026-43499 (GhostLock) como punto de partida.

> **Aviso**: este repositorio **no contiene ni distribuye el exploit**, codigo
> de ataque, offsets, direcciones de kernel, binarios ni material replicable.
> Es un diario de ingenieria, arquitectura y resultados a alto nivel. La
> investigacion se realizo sobre un dispositivo propio, sin lucro y sin afectar
> a terceros.

## Resumen

El objetivo fue conseguir root persistente-durante-la-sesion en el dispositivo
**sin PC, sin ADB y sin Shizuku tras cada reinicio**, con una app gestora
visual en el propio telefono, y despues restaurar SELinux en modo Enforcing.

Resultado final validado en arranques limpios:

- La app gestora arranca sola en `BOOT_COMPLETED` y ejecuta el flujo de root.
- Tras el arranque, `su -c id` devuelve `uid=0(root)` desde otras apps
  (app de prueba y Termux) y desde la propia UI del manager.
- El manager expone allowlist por UID, estado del daemon, logs y prueba de `su`.
- SELinux vuelve a **Enforcing** automaticamente tras el root, con una
  politica extendida compilada en el dispositivo.
- El root es temporal (RAM): un reinicio lo limpia y el manager lo vuelve a
  aplicar solo.

## Fases

| Fase | Contenido | Estado |
|---|---|---|
| 0 | Alcance, etica y base documental | Completada |
| 1 | Manager visual, daemon de root en espacio de usuario, `su` y espejo de `/system/bin` | Completada |
| 2 | Auto-root desde la app en arranque limpio Enforcing, sin ADB ni Shizuku | Completada |
| 3 | Restauracion de SELinux Enforcing con politica extendida | Completada (dominio root permisivo) |
| 4 | Repositorio documental publico (este borrador) | Publicada (v1) |

## Estructura

- `docs/bitacora-fases.md`: cronologia y retos a alto nivel.
- `docs/arquitectura.md`: componentes y flujo de arranque.
- `docs/resultados.md`: que se valido y con que limites.
- `docs/seguridad-y-etica.md`: alcance, divulgacion y no distribucion.
- `docs/lecciones-aprendidas.md`: aprendizajes de ingenieria.

## Estado

Documentacion publica v1.
Sitio: https://jaimepa17.github.io/ghostlock-sm-n976u-documental/
