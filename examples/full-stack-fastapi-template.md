> Informe generado por la skill en una corrida real con `claude -p "Revisá la seguridad de este proyecto…"`
> sobre [fastapi/full-stack-fastapi-template](https://github.com/fastapi/full-stack-fastapi-template) (commit f8c6c14).
> Los arreglos se aplicaron solo en una copia local; no se envió nada al proyecto. Texto sin editar.

# Auditoría de seguridad — full-stack-fastapi-template (2026-11-30, commit f8c6c14)

## Stack detectado
- Backend: Python 3.14 / FastAPI + SQLModel + PyJWT + pwdlib (`backend/`) → pack `stacks/python.md`
- Frontend: React + Vite + TanStack Router, SPA estática servida por FastAPI (`frontend/`) → sin pack de frontend, búsquedas genéricas (`stacks/_generico.md`)
- Emails: react-email (`packages/react-email/`, solo build) → búsquedas genéricas
- Contenedores: `backend/Dockerfile`, `frontend/Dockerfile.playwright`, `compose.yml`, `compose.override.yml` (dev), `compose.deploy.yml` (prod, Traefik + Let's Encrypt) → pack `stacks/docker-github-actions.md`
- CI/CD: 15 workflows en `.github/workflows/` + `actions.lock` (`gh actions-lock`), deploy a FastAPI Cloud (`deploy.yml`) o Docker Compose en runner self-hosted (`deploy-docker-compose.yml`) → pack `stacks/docker-github-actions.md`

## Resultado

| ID | Punto | Estado | Severidad | Evidencia / detalle |
|----|-------|--------|-----------|---------------------|
| SEC-1 | Sin secretos versionados | OK | — | Búsqueda de llaves privadas, AWS, GitHub, Stripe, Slack, Google y literales `password/secret/token=` sin coincidencias. Historial: 0 commits con llaves privadas, AWS o `sk_live_`, y ningún `*.pem`/`*.key`. El `.env` versionado solo tiene placeholders (`changethis`) en `SECRET_KEY`, `FIRST_SUPERUSER_PASSWORD` y `POSTGRES_PASSWORD`. |
| SEC-2 | Archivos sensibles ignorados | Hallazgo | Baja | `.env` está versionado a propósito (plantilla) y no figura en `.gitignore`: al completarlo con valores reales es fácil commitearlos. El `.dockerignore` raíz no excluía `.env` → **arreglado** (ver abajo). `.fastapicloudignore` ya excluye `.env`. |
| SEC-3 | Producción falla cerrada si falta configuración | Hallazgo | Media | `config.py:84-94` rechaza `changethis`, pero solo si `FASTAPI_ENV != "development"`, y el `.env` versionado fija `FASTAPI_ENV=development` (`.env:2`). En `deploy.yml:43-50` el `prestart.sh` corre en `backend/` y `Settings` lee `../.env` (`config.py:18`). Si falta un secreto en GitHub (llega vacío y `env_ignore_empty=True`), se usa el placeholder del `.env` con un simple warning y el superusuario de producción queda creado con contraseña `changethis`. `compose.override.yml:66` también activa `development`, y un `docker compose up` sin `-f` en un servidor habilita el router `/private` sin auth. El camino `compose.yml + compose.deploy.yml` sí falla cerrado (`${VAR:?}`). |
| SEC-4 | Debug/docs apagados en prod | Hallazgo | Baja | Swagger/ReDoc/OpenAPI públicos en todos los entornos (`backend/app/main.py:21-25`). El router `private` (alta de usuarios sin auth) solo se monta en `development` (`api/main.py:13-14`): OK. Adminer público → ver RED-5. |
| SEC-5 | Secretos fuertes y rotables | Hallazgo | Baja | `SECRET_KEY` es obligatoria y viene de entorno, pero no se valida largo ni entropía (`config.py:23`). Una sola clave HS256 firma access tokens y tokens de reset (`security.py:24`, `utils.py:110-115`). Rotarla invalida todas las sesiones y no hay soporte de varias claves (`kid`). |
| AUTH-1 | KDF lenta | OK | — | Argon2 con bcrypt de fallback y rehash al loguear (`core/security.py:11-16,30-33`, `crud.py:37-42`). |
| AUTH-2 | Política de contraseñas | Hallazgo | Baja | Mínimo 8 y máximo 128, sin reglas de composición (`models.py:22,27,37,46-47,126`): OK. Cambiar la contraseña pide la actual (`users.py:110-112`): OK. No se chequea contra contraseñas comunes o filtradas. |
| AUTH-3 | Freno a fuerza bruta | Hallazgo | Alta | No hay rate limit en ningún endpoint (búsqueda de `slowapi`, `Limiter` y `ratelimit` sin resultados; Traefik sin middleware `ratelimit`). Expuestos: `/login/access-token`, `/users/signup` y `/password-recovery/{email}`, que además permite inundar de correos a un tercero (`login.py:23,53`, `users.py:146`). |
| AUTH-4 | Sin enumeración de usuarios | Hallazgo | Baja | Login: mensaje genérico y hash dummy contra timing (`crud.py:31-36`, `login.py:34`). Recuperación: respuesta uniforme (`login.py:60-74`). Ambos OK. Pero `/users/signup` responde "already exists" (`users.py:151-156`), lo que filtra qué emails están registrados. |
| AUTH-5 | Tokens validados del todo | Hallazgo | Media | Firma con algoritmo fijo y `exp` validado (`deps.py:31-33`, `utils.py:121-123`): OK. El access token dura 8 días (`config.py:24-25`). No hay claim de tipo ni `aud`: access y reset usan la misma clave y el mismo `sub`, y solo los separa que uno lleva un UUID y el otro un email. |
| AUTH-6 | Ciclo de vida de la sesión | Hallazgo | Media | Los JWT son stateless y no hay revocación: logout solo borra en el cliente (`useAuth.ts:57`). Cambiar o resetear la contraseña no invalida los tokens emitidos (`users.py:103-121`, `login.py:77-97`). El token de reset se puede reusar durante 48 h (`config.py:57`, `utils.py:105-125`). Usuario borrado o inactivo queda bloqueado (`deps.py:39-43`): OK. |
| AUTH-7 | Cookies y CSRF | N/A | — | La sesión viaja como `Authorization: Bearer` (`OAuth2PasswordBearer`, `deps.py:16`). No hay cookies de sesión. |
| AUTH-8 | Sin cuentas por defecto | OK | — | El superusuario se crea desde `FIRST_SUPERUSER*` de entorno (`core/db.py:24-33`) y `changethis` se rechaza fuera de `development`. Hay una salvedad en SEC-3. No hay backdoors: `/private` solo existe en dev. |
| AZ-1 | Denegar por defecto | Hallazgo | Baja | La auth es opt-in por endpoint (`CurrentUser` / `get_current_active_superuser`), sin dependencia a nivel router. Revisé todos los endpoints: los públicos son solo login, signup, password-recovery, reset-password y health-check, que es lo esperado. Un endpoint nuevo nace público si se olvida la dependencia. |
| AZ-2 | Filtro por dueño (IDOR) | OK | — | Items: listado filtrado por `owner_id` (`items.py:28-41`) y get, put y delete verifican el dueño o el superusuario (`items.py:56,89,109`). Users: `/{user_id}` devuelve 403 si no es el propio usuario y no es superusuario (`users.py:169-179`). El usuario siempre sale del token. |
| AZ-3 | Funciones privilegiadas en servidor | OK | — | `get_current_active_superuser` protege list, create, patch y delete de usuarios, `test-email` y el HTML de recovery (`users.py:34,55,184,214`, `utils.py:13`, `login.py:102`). |
| AZ-4 | Mass assignment / sobreexposición | OK | — | `UserRegister` no tiene `is_superuser`, `UserUpdateMe` solo `full_name/email`, `ItemUpdate` sin `owner_id` y `UserPublic` sin `hashed_password` (`models.py:25-48,59-62,81-83`). |
| AZ-5 | Tests de aislamiento | OK | — | `test_items.py:55,114,154` (otro usuario recibe 403 en read, update y delete). `test_users.py:117`. |
| IN-1 | Validación en servidor | OK | — | Esquemas Pydantic/SQLModel con `max_length`. Nota menor: `/password-recovery/{email}` recibe `str` y no `EmailStr` (`login.py:54`). |
| IN-2 | Consultas parametrizadas | OK | — | Todo por ORM (`select().where(...)`). El SQL crudo aparece solo en una migración, con literales estáticos (`alembic/versions/d98dd8ec85a3_*.py`). No se usa shell. |
| IN-3 | Sin ejecución dinámica | Hallazgo | Baja | No hay `pickle`, `eval` ni `yaml.load`. Las plantillas de email usan `jinja2.Template` sin autoescape (`utils.py:25-31`). El template sale de un archivo fijo (no hay SSTI), pero los valores (`username`, `password`) se insertan sin escapar en el HTML del correo. |
| IN-4 | Límites de recursos | Hallazgo | Baja | `limit` sin tope en `GET /items/` (`items.py:15`) y `GET /users/` (`users.py:37`); se puede pedir `limit=10000000`. El envío de emails no tiene cuota (ver AUTH-3). |
| IN-5 | SSRF / terceros | N/A | — | El backend no hace requests HTTP a URLs del usuario. Las salidas son SMTP y Sentry, ambas con destino fijo por configuración. |
| IN-6 | Lógica de negocio | OK | — | No hay dinero, cupos ni flujos multi-paso. El email es único por constraint en la base (`models.py:14`). |
| IN-7 | XSS en frontend | OK | — | React escapa por defecto. Sin `dangerouslySetInnerHTML` ni `innerHTML` en `frontend/src`. Falta CSP (ver RED-2). |
| IN-8 | Archivos subidos | N/A | — | No hay uploads. |
| LOG-1 | Errores genéricos | OK | — | Sin `debug=True`. Las excepciones no controladas las maneja `ServerErrorMiddleware` de Starlette y responden un 500 genérico. Los `HTTPException` tienen mensajes acotados. |
| LOG-2 | Handler de último recurso | OK | — | Usa el handler por defecto de Starlette. Si falla JWT o la base, `get_current_user` deniega (`deps.py:30-43`). |
| LOG-3 | Logs sin secretos ni PII | Hallazgo | Media | El alta de usuario por admin manda la **contraseña en claro por email** (`users.py:69-77`, `utils.py:87-102`, `new_account.html`). `/password-recovery/{email}` pone el email en el path, así que queda en el access log de Traefik (`compose.yml`, `--accesslog`). |
| LOG-4 | Eventos de seguridad | Hallazgo | Media | No se loguean logins exitosos o fallidos, tokens inválidos ni accesos denegados: no hay logger en `login.py` ni en `deps.py`. |
| LOG-5 | Logs a prueba de inyección | OK | — | El único log con datos variables es la respuesta SMTP (`utils.py:57`), sin input del usuario. |
| RED-1 | HTTPS | OK | Info | `compose.deploy.yml` redirige HTTP a HTTPS y usa certificados de Let's Encrypt. `VITE_API_URL=http://localhost` es solo para dev; `deploy.yml` lo deja vacío. Verificar en el entorno: `curl -sI http://<dominio>` (debe dar 301) y `testssl.sh <dominio>`. |
| RED-2 | Cabeceras de seguridad | Hallazgo | Media | Sin HSTS, CSP, `X-Content-Type-Options`, `X-Frame-Options`/`frame-ancestors` ni `Referrer-Policy`, ni en la app (`main.py`) ni en Traefik (`compose*.yml`). Agrava CLI-1 (token en `localStorage`). |
| RED-3 | CORS cerrado | OK | — | `allow_origins=[settings.FRONTEND_HOST]` (`main.py:26-32`). `allow_credentials=True` con origen fijo, y la auth es Bearer. Métodos y headers `*` (mejorable, impacto bajo). |
| RED-4 | Clientes validan certificados | OK | — | Sin `verify=False`, `CERT_NONE` ni `rejectUnauthorized`. SMTP con TLS por defecto (`config.py:41`). |
| RED-5 | Servicios internos no expuestos | Hallazgo | Alta | **Adminer (panel web de la base) publicado a internet** en `adminer.<DOMAIN>` en producción (`compose.yml:39-50` + `compose.deploy.yml:39-46`), sin ninguna capa extra de auth. La app se conecta como superusuario `postgres` (`compose.yml:66`). El puerto 5432 no se publica en deploy: OK (solo `compose.override.yml:27-28`, dev). |
| RED-6 | Cabeceras de proxy | Hallazgo | Info | `fastapi run` (uvicorn) solo confía en `X-Forwarded-*` desde 127.0.0.1. Detrás de Traefik la app ve la IP del contenedor proxy. Cuando se agregue rate limit (AUTH-3), configurar `--forwarded-allow-ips` con la red de Traefik o limitar en Traefik. |
| RED-7 | Pinning móvil | N/A | — | No hay app móvil. |
| CLI-1 | Tokens en almacenamiento seguro | Hallazgo | Media | El JWT (8 días) se guarda en `localStorage` (`frontend/src/hooks/useAuth.ts:45`, `main.tsx:19`). Un XSS lo roba, y no hay CSP. |
| CLI-2 | Sin secretos en el bundle | OK | — | La única variable `VITE_*` es `VITE_API_URL` (`frontend/src/vite-env.d.ts:4`). |
| CLI-3 | Sin fugas locales | OK | — | Logout y 401/403 borran el token (`useAuth.ts:57`, `main.tsx:24-28`). |
| CLI-4 | WebViews / deep links | N/A | — | No hay app móvil. |
| CLI-5 | Permisos del SO | N/A | — | No hay app móvil. |
| CLI-6 | Auth local | N/A | — | No hay app móvil. |
| CLI-7 | OTA / plataforma mínima | N/A | — | No hay app móvil. |
| DEP-1 | Lockfiles | OK | — | `uv.lock` y `bun.lock` versionados. Docker usa `uv sync --frozen` y CI usa `bun ci`. |
| DEP-2 | Sin vulnerabilidades altas/críticas | Hallazgo | Media | `uvx pip-audit` (deps de runtime exportadas de `uv.lock`): sin vulnerabilidades. `bun audit --prod`: 27 (1 crítica, 16 altas, 8 moderadas, 2 bajas). Las altas y críticas están en `seroval` (vía `@tanstack/router-core`, crítica GHSA-p6vx-979v-rg4c), `fast-uri`, `follow-redirects` (vía axios), `engine.io`, `brace-expansion` y `source-map-js`. La mayoría son de build o devtools y el frontend se sirve estático, así que la explotación directa es limitada. |
| DEP-3 | Actualización automática | OK | — | `.github/dependabot.yml` cubre github-actions, uv, bun, docker y docker-compose. |
| DEP-4 | Inventario / sin uso | Hallazgo | Info | No se genera SBOM. Se puede con `uv export` y `bun pm ls`, o con `syft`/`trivy fs --format cyclonedx`. No se analizaron dependencias sin uso. |
| DEP-5 | Origen de dependencias | OK | — | Sin `git+`, `github:` ni índices alternativos en `pyproject.toml`/`package.json`. |
| CONT-1 | No correr como root | Hallazgo | Media | `backend/Dockerfile` no define `USER`: el backend corre como root. Traefik monta `/var/run/docker.sock` (`compose.yml:6`). El `:ro` no limita la API de Docker, así que comprometer el proxy equivale a root en el host. |
| CONT-2 | Base mínima y fijada | Hallazgo | Baja | `python:3.14` completa, no slim (`backend/Dockerfile:18`). Tags flotantes: `oven/bun:1`, `python:3.14`, `postgres:18`, `traefik:v3.7` y `adminer` sin tag. Multi-stage para el frontend: OK. `Dockerfile.playwright:8` usa `curl … \| bash` para instalar bun (imagen solo de test). |
| CONT-3 | Sin secretos en la imagen | OK | — | No hay `ENV`/`ARG` con secretos (`ARG VITE_API_URL` es una URL pública). Los `COPY` son explícitos y no copian `.env`. Ahora además `.dockerignore` excluye `.env`. |
| CONT-4 | Escaneo de imagen | Hallazgo | Baja | Ningún workflow corre trivy, grype ni docker scout. |
| CONT-5 | Runtime acotado | Hallazgo | Baja | `restart` y healthchecks presentes, y en deploy solo Traefik publica puertos: OK. Faltan límites de memoria/CPU, `cap_drop: [ALL]`, `no-new-privileges` y `read_only`. |
| CI-1 | Permisos mínimos del token | OK | — | Los 15 workflows declaran `permissions:` a nivel global. |
| CI-2 | Actions fijadas | OK | — | Los workflows referencian tags, pero `.github/workflows/actions.lock` (generado por `gh actions-lock`) fija cada action a su SHA, y Dependabot cubre github-actions. Nota: `setup-uv` usa `version: "latest-known"`. |
| CI-3 | Sin código no confiable con privilegios | OK | — | 4 workflows con `pull_request_target` (`add-to-project`, `detect-conflicts`, `guard-dependencies`, `issue-manager`): ninguno hace checkout ni ejecuta código del PR. `smokeshow.yml` (`workflow_run`) solo sube el artefacto de cobertura y no lo ejecuta. Las expresiones `github.event.*` van por `env:`. zizmor corre en CI. |
| CI-4 | Higiene de secretos | Hallazgo | Media | Los deploys no usan `environment:` (`deploy.yml`, `deploy-docker-compose.yml`): los secretos de producción están disponibles para cualquier workflow y rama, sin aprobación. `deploy-docker-compose.yml` corre en un runner **self-hosted** por `workflow_dispatch` desde cualquier rama. `issue-manager.yml:30-31` hace echo de `toJson(github)` (el token se enmascara; Info). |
| CI-5 | Controles automáticos | Hallazgo | Baja | Hay tests, pre-commit y zizmor. No hay escaneo de secretos, SCA (`pip-audit`/`bun audit`) ni escaneo de imagen en los PR. `pre-commit.yml:63` usa `continue-on-error: true` (con verificación posterior de cambios). |
| CI-6 | Deploy controlado | Hallazgo | Media | `deploy.yml` deploya en cada push a `master` sin `needs:` de los tests. `deploy-docker-compose.yml` hace `docker compose build` en el servidor desde la ref que se elija. La protección de rama y los reviews no se ven desde el repo: verificar en Settings → Branches. |

Resumen: 26 OK · 27 Hallazgos (0 crít., 2 altas, 11 medias, 12 bajas, 2 info) · 8 N/A

## Arreglado en esta pasada
- SEC-2 / CONT-3: el `.dockerignore` raíz ahora excluye `.env`, `.env.*` (salvo `.env.example`), `*.pem` y `*.key` (`.dockerignore:11-16`). Así el `.env` raíz ya no entra al contexto de build (`compose.yml` construye con `context: .`).
  - Verificado por inspección: ningún `COPY`/`ADD` de `backend/Dockerfile` ni de `frontend/Dockerfile.playwright` usa el `.env` raíz. Los patrones de `.dockerignore` están anclados a la raíz del contexto, así que `frontend/.env` (que Vite usa en el build) no se ve afectado.
  - No se pudo correr `docker build`: el daemon de Docker no está disponible en este entorno. Conviene confirmarlo con `docker compose build`.

## Pendiente (por prioridad)
1. [Alta] RED-5 — Sacar Adminer de `compose.deploy.yml`, o protegerlo con `basicAuth`/`ipAllowList` de Traefik o un túnel SSH. Crear un usuario de Postgres sin privilegios de superusuario para la app. No se tocó porque cambia la topología de deploy.
2. [Alta] AUTH-3 — Rate limit por IP y por cuenta en login, signup, password-recovery y reset-password, con `slowapi` y backend Redis si hay varios workers, o con el middleware `ratelimit` de Traefik. Configurar RED-6 junto con esto. Es una dependencia y un cambio de comportamiento nuevos.
3. [Media] SEC-3 — Sacar `FASTAPI_ENV=development` del `.env` versionado (o renombrarlo a `.env.example`), o pasar `FASTAPI_ENV` vacío explícitamente en `deploy.yml`, y fallar si un secreto llega vacío. Cambia el flujo de desarrollo local.
4. [Media] AUTH-5 / AUTH-6 — Bajar la vida del access token (15–60 min) y agregar refresh tokens rotables con revocación. Agregar un claim `type` (`access`/`reset`) y validarlo. Hacer el token de reset de un solo uso (por ejemplo, incluir un hash de `hashed_password` en el token) e invalidar las sesiones al cambiar la contraseña. Es un cambio del flujo de auth.
5. [Media] RED-2 / CLI-1 — Agregar un middleware `headers` en Traefik o en la app con HSTS, CSP, nosniff, `frame-ancestors 'none'` y `Referrer-Policy`. Evaluar mover el token a una cookie `HttpOnly; Secure; SameSite=Strict` (requiere CSRF). No se puede verificar sin el entorno desplegado.
6. [Media] CI-4 / CI-6 — Mover los secretos de deploy a un environment `production` con reviewers y rama `master`, agregar `needs:` sobre los tests y limitar `workflow_dispatch` del deploy self-hosted a `master`. Se configura en GitHub, no en el repo.
7. [Media] CONT-1 — Agregar un usuario no root en `backend/Dockerfile` (`useradd` + `USER app`) y revisar los bind-mounts de dev y tests (`htmlcov`). Para Traefik, usar un docker-socket-proxy en lugar del socket directo. No se tocó porque puede romper `compose.override.yml` y los tests en contenedor, y no se pudo construir la imagen.
8. [Media] LOG-3 — No enviar la contraseña por email en el alta: mandar un link de "definí tu contraseña" con token. Pasar `/password-recovery/{email}` a body (cambia el contrato de la API).
9. [Media] LOG-4 — Loguear login OK/fallido, token inválido y 403, con user id, IP y timestamp (sin email ni contraseña).
10. [Media] DEP-2 — `bun audit fix` (dentro de rangos) y subir `@tanstack/*`, axios y react-email. Revalidar con `bun run build` y Playwright. Son muchos cambios de lockfile para esta pasada.
11. [Baja] SEC-5 — Validar en `config.py` que `SECRET_KEY` tenga ≥ 32 bytes; claves separadas para access y reset.
12. [Baja] AUTH-4 — Que el signup responda igual exista o no la cuenta (email de confirmación).
13. [Baja] IN-4 — `limit: int = Query(100, le=100)` en `items.py` y `users.py` (cambia el contrato).
14. [Baja] SEC-4 — `openapi_url=None` fuera de dev si la API no es pública a propósito; el frontend genera el cliente desde ese JSON en dev.
15. [Baja] IN-3 — Usar `jinja2.Environment(autoescape=True)` para los emails.
16. [Baja] AUTH-2 — Chequear contra una lista de contraseñas filtradas (por ejemplo, k-anonimato de HIBP) y subir el mínimo a 12.
17. [Baja] AZ-1 — Proteger los routers con `dependencies=[Depends(get_current_user)]` y abrir solo la allowlist.
18. [Baja] SEC-2 — Renombrar `.env` a `.env.example` y agregar `.env` a `.gitignore` (cambia el onboarding documentado).
19. [Baja] CONT-2 / CONT-4 / CONT-5 / CI-5 — Imagen `python:3.14-slim` con digest, tag fijo para Adminer, trivy en CI, `cap_drop`/`no-new-privileges`/límites en el compose de deploy, gitleaks y `pip-audit`/`bun audit` en CI.

## Límites de esta auditoría
- No se pudo correr `docker build` ni levantar el stack (sin daemon de Docker), y tampoco la suite de tests del backend (requiere Postgres). El único cambio no toca código Python ni TypeScript.
- Las cabeceras, el TLS y la exposición real de Adminer solo se pueden confirmar contra el entorno desplegado: `curl -sI https://<dominio>`, `curl -sI https://adminer.<dominio>`, `testssl.sh <dominio>`.
- La protección de rama, los environments, el escaneo de secretos nativo de GitHub y los secretos configurados no son visibles desde el repo.
- No hay gitleaks, trivy ni osv-scanner instalados. El historial se revisó con `git log -G` sobre patrones de llaves privadas, AWS y Stripe, no con un escáner completo.
- `bun audit` reporta por paquete y no por alcanzabilidad: no se analizó si el código vulnerable de `seroval` y compañía se ejecuta en el bundle del navegador.
