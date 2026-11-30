# 05 · Errores y logs

### LOG-1 · Errores genéricos hacia afuera
- **Revisar:** las respuestas de error tienen un formato único y no incluyen stack traces, mensajes de excepción
  internos, SQL, rutas del servidor ni versiones.
- **Por qué:** un stack trace le dice al atacante el framework, la versión y por dónde seguir.
- **Cómo se ve:** `server.error.include-stacktrace=always`, `res.status(500).send(err.stack)`, páginas de debug de Django/Flask.
- **OWASP:** ASVS 16.5.1, 13.4.2, 13.4.6 · API8:2023

### LOG-2 · Manejador de último recurso y fallo seguro
- **Revisar:** hay un handler global que captura toda excepción no prevista y responde 500 genérico; cuando falla
  una dependencia (base, API externa) la app deniega en vez de abrir.
- **Por qué:** sin handler global cada error nuevo se muestra con el formato por defecto del framework.
- **Cómo se ve:** `catch (e) { return next() }` en un middleware de auth; sin `@ControllerAdvice`/error middleware.
- **OWASP:** ASVS 16.5.3, 16.5.4

### LOG-3 · Logs sin secretos ni PII innecesaria
- **Revisar:** no se loguean contraseñas, tokens, headers `Authorization`, cookies, bodies completos ni datos
  personales que no hagan falta (usar IDs). Vale también para `console.log`/`print` en apps cliente.
- **Por qué:** los logs se copian a más lugares y con más accesos que la base.
- **Cómo se ve:** `log.info("login " + email + " " + password)`, middleware que loguea request bodies, `console.log(token)`.
- **OWASP:** ASVS 16.2.5 · MASVS-STORAGE-2

### LOG-4 · Eventos de seguridad registrados
- **Revisar:** se loguean logins exitosos y fallidos, bloqueos por rate limit, accesos denegados y errores de
  validación de token, con cuándo, quién (ID), desde dónde y qué.
- **Por qué:** sin estos eventos un ataque en curso es invisible y después no hay cómo reconstruirlo.
- **Cómo se ve:** el único log de auth es un `debug` que en prod está apagado.
- **OWASP:** ASVS 16.2.1, 16.3.1, 16.3.2

### LOG-5 · Logs a prueba de inyección
- **Revisar:** logging estructurado (JSON) o con parámetros, sin concatenar input crudo con saltos de línea.
- **Por qué:** un `\n` en un username fabrica líneas de log falsas.
- **Cómo se ve:** `log.info("user=" + username)` con input sin sanear y formato de texto plano.
- **OWASP:** ASVS 16.4.1
