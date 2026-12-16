# Bitacora de fases

## Fase 0 - Alcance y etica

Investigacion personal sobre un dispositivo propio (Samsung Galaxy Note10+ 5G
SM-N976U, Android 12, kernel 4.14.190). Se descarto tocar bootloader,
particiones o firmware. Todo el trabajo vivo es temporal (RAM) y se pierde al
reiniciar. No se publica ni se comparte el exploit.

## Fase 1 - Gestor en espacio de usuario

Se construyo una app gestora con interfaz visual y un daemon de root en
espacio de usuario que ofrece un `su` compatible con apps. El daemon aplica
una allowlist por UID y atiende peticiones de `su` pasando descriptores de
entrada/salida. Para que `su` fuese visible globalmente se crea un espejo de
`/system/bin` en el arranque, respetando las restricciones de ejecucion del
dispositivo (DEFEX).

## Fase 2 - Auto-root sin PC

El reto era lanzar el flujo de root desde una app normal en un arranque limpio
con SELinux Enforcing, sin ADB ni Shizuku:

- Deteccion del desplazamiento KASLR (slide) sin permisos de perf, mediante
  un oraculo de tiempos de fallo de memoria y validacion por consistencia.
- Ajuste de la gestion de memoria del proceso para que las fases de root
  fuesen deterministas tras reinicios.
- Limpieza del filtro seccomp heredado de la app.
- Empaquetado completo dentro del APK: exploit, helper, perfil, assets y
  libs, sin rutas externas de ADB.
- `BOOT_COMPLETED` + foreground service + reintentos para lanzar el flujo.
- Despues del root: restauracion del estado del proceso, handoff a `su` y
  `lsrootd`, y montaje de `/system/bin` en el namespace adecuado para que
  otras apps y el shell lo vean.

Resultado: 4/4 arranques limpios consecutivos con la app de pruebas y 2/2 con
la app gestora integrada, sin panics en la version final.

## Fase 3 - Volver a SELinux Enforcing

Tras el root inicial el dispositivo quedaba en SELinux Permissive. Se compilo
en el propio telefono una politica SELinux extendida a partir de las fuentes
CIL del dispositivo, anadiendo solo las reglas necesarias para que las apps
autorizadas puedan ejecutar el `su` del gestor y comunicarse con el daemon.
El dominio de root actual queda permisivo en esta fase; el resto del sistema
vuelve a Enforcing. Validado en dos arranques limpios consecutivos y con
pruebas de `su` desde Termux, app de prueba y manager.

## Fase 4 - Este repositorio documental

Recopilacion sanitaria de la experiencia: arquitectura, resultados, limites y
lecciones, sin material explotable ni datos personales.
