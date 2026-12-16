# Resultados y limites

## Validado

- **Auto-root en arranque limpio Enforcing** sin ADB ni Shizuku: la app
  gestora se inicia sola desde `BOOT_COMPLETED` y completa el flujo.
- **Repetibilidad**: varios arranques limpios consecutivos con exito; la
  version final del manager se valido en dos arranques limpios adicionales.
- **`su` funcional**:
  - Desde una app de prueba: `su -c id` devuelve `uid=0(root)`.
  - Desde Termux: `su -c id` devuelve `uid=0(root)` (UID de Termux autorizado
    desde la UI del manager).
  - Desde el propio manager (boton "Probar su"): `uid=0(root)`.
- **Allowlist por UID persistente** entre reinicios.
- **UI visual** con estado del daemon, lista de apps, allowlist y logs.
- **Fase 3**: tras el auto-root, SELinux vuelve a **Enforcing** de forma
  automatica; `su` sigue funcionando desde apps y Termux.
- **Estabilidad**: sin panics en los arranques finales de Fase 2 y Fase 3;
  comprobaciones de varios minutos con el mismo arranque y Enforcing activo.

## Limites conocidos

- El root es **temporal**: un reinicio lo elimina y el manager lo re-aplica al
  arrancar.
- En Fase 3 el dominio de root usado por el daemon/script sigue siendo
  permisivo; el resto del sistema queda en Enforcing. Endurecerlo con un
  dominio root dedicado queda como trabajo futuro.
- El dispositivo puede tardar decenas de segundos desde el arranque hasta que
  el root esta disponible (tiempo del flujo de auto-root + compilacion de la
  politica).
- El funcionamiento depende de la version concreta de Android/kernel y del
  dispositivo; no es portable sin adaptacion.
- No se distribuye el exploit ni binarios; este repositorio es solo
  documental.
