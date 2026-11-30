# auditoria-seguridad · skill de Claude Code

Una skill de [Claude Code](https://code.claude.com) que audita la seguridad de un proyecto entero
(API/backend, web o app móvil, en cualquier lenguaje) contra un checklist fijo mapeado a OWASP.
Detecta el stack, recorre 10 bloques y 61 puntos, arregla en la misma pasada lo chico y seguro, y
termina con un informe de formato fijo: **OK / Hallazgo / N/A** por punto, con severidad y evidencia.

## Qué revisa

| # | Bloque | Ejemplos de puntos |
|---|--------|--------------------|
| 01 | Secretos y configuración por entorno | secretos versionados, defaults inseguros en prod, debug y Swagger expuestos |
| 02 | Autenticación y sesiones | KDF de contraseñas, fuerza bruta, enumeración, validación de JWT, refresh rotativo, cookies/CSRF |
| 03 | Autorización y aislamiento | deny by default, IDOR/BOLA, funciones de admin, mass assignment, tests entre usuarios |
| 04 | Entradas y lógica de negocio | validación en servidor, inyección, deserialización, límites, SSRF, dinero y transacciones, XSS, uploads |
| 05 | Errores y logs | sin stack traces, handler global, logs sin secretos ni PII, eventos de seguridad |
| 06 | Red y TLS | HTTPS, cabeceras, CORS, verificación de certificados, servicios internos, proxies, pinning |
| 07 | Almacenamiento en clientes y móvil | Keychain/Keystore, secretos en el bundle, WebViews y deep links, permisos, OTA |
| 08 | Dependencias y cadena de suministro | lockfiles, CVEs, Dependabot/Renovate, origen de paquetes |
| 09 | Contenedores | usuario no root, imagen base fijada, secretos en capas, escaneo, runtime acotado |
| 10 | CI/CD | permisos del token, actions fijadas por SHA, inyección en workflows, secretos, gates, deploy |

## Stacks con pack

| Pack | Se activa con |
|------|---------------|
| Spring Boot (Java/Kotlin) | `pom.xml` / `build.gradle(.kts)` con `spring-boot` |
| Node (Express, NestJS, Fastify) | `package.json` con `express`, `@nestjs/*`, `fastify`, `koa` |
| Python (Django, FastAPI, Flask) | `requirements*.txt`, `pyproject.toml`, `Pipfile` |
| Expo / React Native | `package.json` con `expo` o `react-native` |
| Docker + GitHub Actions | `Dockerfile*`, `compose*.yml`, `.github/workflows/` |

¿Otro stack (Go, Ruby, PHP, Flutter, .NET, Rust)? La skill igual aplica el núcleo con
[búsquedas genéricas](skills/auditoria-seguridad/references/stacks/_generico.md) y lo aclara en el informe.

## Instalación

Copiá la carpeta `skills/auditoria-seguridad` a uno de estos lugares:

- **En un proyecto** (queda versionada con el repo): `.claude/skills/auditoria-seguridad/`
- **Para todos tus proyectos**: `~/.claude/skills/auditoria-seguridad/`

Si el build del proyecto escanea todo el árbol (por ejemplo el checkstyle `nohttp` de Spring), los
ejemplos de `http://` de la skill pueden hacerlo fallar: excluí `.claude/` de ese check o instalala en `~/.claude/skills/`.

```bash
git clone https://github.com/MaxiEscobarGit/claude-skill-auditoria-seguridad.git
```

```bash
mkdir -p ~/.claude/skills && cp -r claude-skill-auditoria-seguridad/skills/auditoria-seguridad ~/.claude/skills/
```

## Uso

Claude Code la activa solo cuando el pedido encaja con la descripción. Por ejemplo:

```text
> revisá la seguridad de este proyecto
> mañana deployamos, ¿está todo bien en seguridad?
> cambié el login y los refresh tokens, chequealo
> actualicé dependencias y el Dockerfile, fijate que no haya quedado nada inseguro
```

También se puede invocar directo con `/auditoria-seguridad`. Si querés el informe sin cambios en el
código, pedí "solo informe".

Reglas que sigue siempre:

- **Nunca imprime un secreto**: reporta solo `archivo:línea` y el tipo.
- **Arregla en la pasada solo lo chico y seguro** (config o pocas líneas, reversible, verificable con
  los tests existentes). Lo grande, como rotar secretos, cambiar el modelo de permisos o subir versiones
  mayores, queda en pendientes con prioridad.
- **Sin evidencia no hay OK**: cada punto cita un archivo, una línea o un comando.

### Informe

```markdown
# Auditoría de seguridad — <proyecto> (<fecha>, commit <sha>)
## Stack detectado
## Resultado            ← tabla ID | Punto | Estado | Severidad | Evidencia, con los 61 puntos
## Arreglado en esta pasada
## Pendiente (por prioridad)
## Límites de esta auditoría
```

En [`examples/`](examples/) hay dos informes de corridas reales contra proyectos públicos:
[spring-petclinic](examples/spring-petclinic.md) (Spring Boot) y
[full-stack-fastapi-template](examples/full-stack-fastapi-template.md) (FastAPI + React + Docker).

## Mapeo a OWASP

Cada punto del checklist cita los requisitos que cubre, verificados contra las fuentes oficiales:

| Estándar | Versión | Dónde se usa |
|----------|---------|--------------|
| [OWASP ASVS](https://github.com/OWASP/ASVS) | 5.0.0 | API y web, todos los bloques (101 requisitos citados) |
| [OWASP MASVS](https://github.com/OWASP/masvs) | 2.1.0 | móvil: almacenamiento, red, plataforma, auth local, código |
| [OWASP API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) | 2023 | API1 a API10 en auth, autorización, entradas y configuración |
| [OWASP Top 10 CI/CD Security Risks](https://owasp.org/www-project-top-10-ci-cd-security-risks/) | — | complemento para el bloque 10 |
| [OWASP Docker Security](https://github.com/OWASP/Docker-Security) | — | complemento para el bloque 09 (D01 a D10) |

Ejemplos: IDOR/BOLA (`AZ-2`) → ASVS 8.2.2, 8.4.1, 10.3.3 · API1:2023. Tokens en almacenamiento
seguro (`CLI-1`) → MASVS-STORAGE-1 · ASVS 14.3.3.

## Cómo sumar un stack

1. Copiá [`references/stacks/_plantilla.md`](skills/auditoria-seguridad/references/stacks/_plantilla.md)
   como `references/stacks/<stack>.md`.
2. Completá los archivos clave y los comandos agrupados por ID del núcleo (`SEC-3`, `AZ-2`, …). Lo que
   no tenga nada propio del stack no se lista: se usa `_generico.md`.
3. Sumá una fila a la tabla "Detectar el stack" de `SKILL.md`.
4. Probalo contra un repo real y abrí un PR con el informe.

## Estructura

```
skills/auditoria-seguridad/
├── SKILL.md                    flujo, reglas, severidad y formato del informe
└── references/
    ├── checklist/              01-secretos-config.md … 10-ci-cd.md
    └── stacks/                 un pack por stack + _generico.md + _plantilla.md
examples/                       informes de corridas reales
```

## Licencia

[MIT](LICENSE)
