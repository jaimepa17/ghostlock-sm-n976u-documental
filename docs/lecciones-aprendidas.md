# Lecciones aprendidas

- **Determinismo en gestores de memoria del kernel**: el exito dependia del
  orden de drenaje de listas parciales y del momento en que se liberaban
  referencias perezosas entre CPUs; limitar el trabajo a CPUs siempre
  disponibles y sincronizar la liberacion hizo el resultado repetible.
- **Mediciones de tiempo en arranque temprano**: un oraculo de tiempos puede
  sufrir ruido de arranque; validar la consistencia del resultado, usar mas
  muestras y reintentar el flujo completo si falla limpio resulto clave.
- **Versionado de politica SELinux**: no basta con compilar los CIL
  principales; hay que incluir los mapeos de compatibilidad de la version de
  vendor y de system_ext/product. Omitirlos produce denegaciones masivas en
  dominios del sistema que acaban en watchdog.
- **Namespaces de montaje**: montar un espejo de `/system/bin` dentro del
  namespace de una app no lo hace visible a otras apps; es necesario entrar
  en el namespace de inicio antes de montar.
- **Procesos de larga duracion en scripts de root**: desacoplar con `setsid`
  las tareas lentas (como compilar la politica) evita que el script principal
  sea terminado antes de completar el trabajo.
- **SELinux y interfaces de usuario**: documentar y probar explicitamente los
  permisos de los sockets abstractos y de ejecucion de `su` para los dominios
  de apps objetivo; el ajuste fino de reglas es mas seguro que relajar todo.
- **Validar con evidencia**: comprobar el estado final (`getenforce`, IDs,
  allowlist, logs) y no asumir exito por la ausencia de errores visibles.
