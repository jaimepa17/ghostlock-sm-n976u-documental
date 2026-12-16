# Arquitectura (alto nivel)

## Componentes

1. **App gestora (Android)**
   - Interfaz visual: estado del daemon, prueba de `su`, lista de apps con
     allowlist por UID, boton de refresco y visor de logs.
   - Empaqueta todos los recursos necesarios (sin depender de ADB).
   - Recibe `BOOT_COMPLETED` y lanza un servicio en primer plano.

2. **Servicio de arranque**
   - Ejecuta el flujo de auto-root al completarse el arranque.
   - Reintenta si un intento termina limpiamente sin exito.
   - Prepara en el almacenamiento privado de la app los assets necesarios
     (perfil, bibliotecas y scripts de soporte).

3. **Handoff y root en espacio de usuario**
   - Tras obtener root en un proceso hijo, se restaura el estado del proceso
     y se lanza un script de arranque como root.
   - El script prepara un daemon en espacio de usuario y un `su` ejecutable
     mediante un espejo de `/system/bin` montado en el namespace de inicio
     para que sea visible por todas las apps.
   - El daemon aplica allowlist por UID, registra peticiones y atiende `su`.

4. **Restauracion de SELinux Enforcing (Fase 3)**
   - Un worker independiente compila y carga una politica SELinux extendida
     usando las fuentes del propio dispositivo y un pequeno conjunto de
     reglas adicionales para `su` y el socket del daemon.
   - Despues devuelve el modo a Enforcing.
   - El dominio de root de esta fase permanece permisivo; el resto de dominios
     (sistema y apps) queda sujeto a la politica normal.

## Flujo de arranque

1. Arranque limpio en Enforcing.
2. `BOOT_COMPLETED` -> servicio del manager.
3. Flujo de root desde la app -> Permissive temporal para completar el root.
4. Restauracion del proceso, lanzamiento de `lsrootd` y del espejo de
   `/system/bin`.
5. Worker de Fase 3 compila/carga la politica extendida y activa Enforcing.
6. Apps autorizadas (y el propio manager) usan `su` con normalidad.

## Principios de diseno

- Todo el root es temporal y se re-aplica en cada arranque.
- La allowlist se guarda en almacenamiento persistente del dispositivo y
  sobrevive a reinicios.
- No se modifica bootloader, particiones ni firmware.
- La app gestora es la unica responsable del ciclo completo (sin PC/ADB).
