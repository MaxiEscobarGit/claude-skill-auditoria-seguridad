---
name: auditoria-seguridad
description: Auditoría de seguridad de un proyecto entero (API/backend, web o app móvil, en cualquier lenguaje) contra un checklist fijo de 10 bloques mapeado a OWASP ASVS 5.0, MASVS 2.1 y API Security Top 10 2023 — secretos y configuración, autenticación y sesiones, autorización e IDOR/BOLA, entradas y lógica, errores y logs, red/TLS/CORS, almacenamiento en el cliente, dependencias, contenedores y CI/CD. Usala cuando pidan "revisá la seguridad", "auditá el proyecto", "security audit/review del repo", antes de un deploy o release, y cuando el usuario cuenta que cambió login, tokens, sesiones, permisos, secretos, CORS, Dockerfiles, workflows o dependencias y pide chequearlo. Produce un informe OK / Hallazgo / N/A por punto con severidad y arregla en la misma pasada solo lo chico y seguro.
---

# Auditoría de seguridad

Revisás el repositorio completo (no solo un diff) contra el núcleo de `references/checklist/`,
usando los comandos del pack del stack en `references/stacks/`. Cada punto termina en **OK**,
**Hallazgo** o **N/A**, siempre con evidencia (`archivo:línea` o el comando que corriste).

## Reglas (no negociables)

1. **Nunca imprimas un secreto.** Ni en el informe, ni en el chat, ni en un commit. Reportá solo
   `archivo:línea` y el tipo ("clave privada", "token de API"). Para buscar, cortá la salida:
   `git grep -nIE '<patrón>' | cut -d: -f1,2`. Si un comando ya lo mostró, no lo repitas.
2. **Arreglá en la pasada solo lo chico y seguro**: un cambio de configuración o de pocas líneas,
   local, reversible, que no cambia contratos de API ni el comportamiento visible y que podés
   verificar con los tests o el build existentes. Ejemplos: agregar `.env` al `.gitignore`,
   apagar stack traces, `permissions:` en un workflow, `USER` en un Dockerfile.
3. **Lo grande se reporta, no se toca**: rotar o purgar secretos, reescribir historial, subir
   versiones mayores, cambiar flujos de auth o el modelo de permisos. Un secreto versionado es
   **Crítica** y la recomendación es rotarlo primero.
4. **Solo lectura fuera del repo**: no deployes, no le pegues a producción, no instales nada global.
   Los audits de dependencias (`npm audit`, `pip-audit`, etc.) están bien.
5. **Sin evidencia no hay OK.** Si algo solo se puede comprobar en el entorno desplegado (cabeceras
   reales, TLS del servidor), marcalo Hallazgo **Info** "verificar en el entorno" con el comando.
6. Si el usuario pide "solo informe", no modifiques nada y listá los arreglos chicos como propuestos.

## 1. Detectar el stack

```bash
git ls-files | grep -vE '(^|/)(node_modules|vendor|dist|build)/' | grep -E \
  '(^|/)(pom\.xml|build\.gradle(\.kts)?|package\.json|requirements[^/]*\.txt|pyproject\.toml|Pipfile|go\.mod|Gemfile|composer\.json|pubspec\.yaml|Cargo\.toml|\.csproj|Dockerfile[^/]*|(docker-)?compose[^/]*\.ya?ml|app\.json|app\.config\.[jt]s)$|^\.github/workflows/|\.gitlab-ci\.yml$'
```

| Archivo que aparece | Qué confirmar | Pack |
|---|---|---|
| `pom.xml`, `build.gradle(.kts)` | dependencia `spring-boot` | `stacks/spring-boot.md` |
| `package.json` con `express`, `@nestjs/*`, `fastify`, `koa` | servidor Node | `stacks/node.md` |
| `package.json` con `expo` o `react-native` | app móvil | `stacks/expo-react-native.md` |
| `requirements*.txt`, `pyproject.toml`, `Pipfile` | `django`, `fastapi`, `flask` | `stacks/python.md` |
| `Dockerfile*`, `compose*.yml`, `.github/workflows/` | — | `stacks/docker-github-actions.md` |
| `go.mod`, `Gemfile`, `composer.json`, `pubspec.yaml`, `Cargo.toml`, `.csproj`, `.gitlab-ci.yml`, frontends sin servidor | — | sin pack → `stacks/_generico.md` |

En un monorepo, cada subproyecto lleva su pack. Lo que no tenga pack igual se audita con
`stacks/_generico.md`, y el informe lo dice en "Stack detectado" ("Go: sin pack, búsquedas genéricas").

## 2. Recorrer el núcleo

Leé cada archivo de `references/checklist/` en orden. Para cada punto:

1. Buscá en el pack del stack la fila con el mismo ID (por ejemplo `AZ-2`) y corré esos comandos.
   Si el pack no lo cubre, usá la búsqueda genérica equivalente de `stacks/_generico.md`.
2. Leé el código que devuelven las búsquedas: un grep vacío no prueba nada por sí solo.
3. Cerrá el punto: **OK** (con evidencia), **Hallazgo** (qué, dónde, severidad, cómo se arregla)
   o **N/A** (por qué no aplica: "no hay cliente móvil", "no usa cookies").

Bloques: `01-secretos-config`, `02-autenticacion-sesiones`, `03-autorizacion`,
`04-entradas-logica`, `05-errores-logs`, `06-red-tls`, `07-almacenamiento-cliente`,
`08-dependencias`, `09-contenedores`, `10-ci-cd`. Un bloque entero puede ser N/A
(por ejemplo `07` en una API sin cliente).

## 3. Arreglar lo chico

Aplicá los arreglos que cumplen la regla 2, uno por uno, y corré los tests o el build del
proyecto después. Si algo se rompe, revertí ese cambio y pasalo a pendientes. No hagas commit
salvo que el usuario lo pida o que las reglas del proyecto (CLAUDE.md) lo indiquen.

## 4. Severidad

| Severidad | Criterio |
|---|---|
| Crítica | Explotable hoy sin credenciales o con datos de otros usuarios: secreto versionado, endpoint sin auth, IDOR, inyección. |
| Alta | Explotable con condiciones razonables: sin rate limit en login, CORS abierto con credenciales, CVE alto en runtime. |
| Media | Debilita una defensa: falta HSTS, logs con PII, imagen como root, action sin fijar. |
| Baja | Endurecimiento o buena práctica con poco impacto directo. |
| Info | Observación o algo a verificar en el entorno desplegado. |

## 5. Informe

Usá siempre este formato (en el idioma del usuario):

```markdown
# Auditoría de seguridad — <proyecto> (<fecha>, commit <sha corto>)

## Stack detectado
- <componente>: <lenguaje/framework> → pack `<archivo>` | sin pack (búsquedas genéricas)

## Resultado
| ID | Punto | Estado | Severidad | Evidencia / detalle |
|----|-------|--------|-----------|---------------------|
| SEC-1 | Sin secretos versionados | OK | — | `git grep …` sin coincidencias fuera de `*.example` |

Resumen: N OK · N Hallazgos (C crít., A altas, M medias, B bajas, I info) · N N/A

## Arreglado en esta pasada
- <ID>: <qué cambió> (`archivo:línea`) — verificado con `<comando>`

## Pendiente (por prioridad)
1. [<Severidad>] <ID> — <qué hacer>, <dónde>, <por qué no se arregló ahora>

## Límites de esta auditoría
- <lo que no se pudo verificar y por qué>
```

La tabla lleva los 61 puntos del núcleo, también los OK y los N/A, así se ve qué se revisó.
La columna Estado solo admite OK, Hallazgo o N/A: lo informativo va como Hallazgo con severidad Info.
Los IDs OWASP de cada punto están en el checklist; no hace falta repetirlos en la tabla.

## Archivos de referencia

- `references/checklist/*.md` — el núcleo: qué revisar, por qué, cómo se ve el problema y su
  mapeo a OWASP (ASVS 5.0, MASVS 2.1, API Top 10 2023; CI/CD Top 10 y Docker Top 10 como complemento).
- `references/stacks/<stack>.md` — comandos y archivos concretos por ID de punto.
- `references/stacks/_generico.md` — búsquedas para stacks sin pack.
- `references/stacks/_plantilla.md` — cómo sumar un stack nuevo.
