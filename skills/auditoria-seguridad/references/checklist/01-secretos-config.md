# 01 · Secretos y configuración por entorno

Formato de cada punto: **Revisar** (qué mirar) · **Por qué** · **Cómo se ve el problema** · **OWASP**.

### SEC-1 · Sin secretos versionados
- **Revisar:** código, archivos de configuración, `docker-compose`, workflows, tests y el historial de git.
  Claves de API, contraseñas de base, llaves privadas (`.pem`, `.key`, `.jks`, `.p12`), tokens de servicios.
- **Por qué:** un repo se clona, se forkea y se cachea; un secreto que entró al historial hay que darlo por filtrado.
- **Cómo se ve:** `password=` con un literal en `application.yml`, `API_KEY = "sk-…"` en código, un `.env` real
  commiteado, una llave en `secrets/` aunque después se haya borrado (sigue en el historial).
- **OWASP:** ASVS 13.3.1 · API8:2023 · MASVS-CRYPTO-2 (claves embebidas en apps)

### SEC-2 · Archivos sensibles ignorados
- **Revisar:** `.gitignore` y `.dockerignore` cubren `.env*` (salvo `*.example`), llaves, keystores, dumps de base,
  `node_modules`, carpetas de build. Los `*.example` solo tienen placeholders.
- **Por qué:** es la defensa que evita el próximo SEC-1, y `.dockerignore` evita que `COPY .` meta secretos o `.git` en la imagen.
- **Cómo se ve:** `.env` fuera del `.gitignore`; no hay `.dockerignore` y el Dockerfile hace `COPY . .`; un `.env.example` con una clave real.
- **OWASP:** ASVS 13.3.1, 13.4.1

### SEC-3 · Producción falla cerrada si falta configuración
- **Revisar:** la config de producción no trae valores por defecto para secretos (`${JWT_SECRET:changeme}`,
  `os.getenv("SECRET", "dev")`), y la app no arranca si falta un secreto o si es el de desarrollo.
- **Por qué:** un default "de dev" que llega a prod es una clave conocida por cualquiera que lea el repo.
- **Cómo se ve:** `SECRET_KEY = os.environ.get("SECRET_KEY", "insecure")`, `process.env.JWT_SECRET || "secret"`.
- **OWASP:** ASVS 13.3.1, 13.4.2 · API8:2023

### SEC-4 · Debug, documentación y monitoreo apagados o protegidos en producción
- **Revisar:** modo debug (`DEBUG=True`, `NODE_ENV` ≠ `production`, `android:debuggable`), consolas y paneles
  (Swagger/OpenAPI, GraphiQL, admin de Django, actuator, `/metrics`, `/debug/pprof`), introspección GraphQL.
- **Por qué:** exponen el mapa de la API, variables de entorno, heap dumps o ejecución de código.
- **Cómo se ve:** `management.endpoints.web.exposure.include=*`, Swagger público en prod, `app.run(debug=True)`.
- **OWASP:** ASVS 13.4.2, 13.4.5, 4.3.2 · API8:2023, API9:2023

### SEC-5 · Secretos con fuerza suficiente y rotables
- **Revisar:** claves de firma (JWT/HMAC) de al menos 256 bits y generadas al azar; secretos leídos de entorno o
  de un gestor, no compilados; existe una forma de rotarlos sin redeploy de código.
- **Por qué:** una clave HMAC corta se rompe por fuerza bruta offline a partir de un solo token.
- **Cómo se ve:** `secret: "mysecret"`, claves derivadas de un string fijo, una sola clave para todo y sin plan de rotación.
- **OWASP:** ASVS 11.2.3, 13.3.4 · API2:2023
