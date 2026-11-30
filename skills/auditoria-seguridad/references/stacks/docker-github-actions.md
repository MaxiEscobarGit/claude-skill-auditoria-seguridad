# Pack: Docker + GitHub Actions

**Se activa con:** `Dockerfile*`, `compose*.yml` / `docker-compose*.yml`, `.github/workflows/*.yml`, `.github/dependabot.yml`.
**Herramientas:** opcionales `hadolint`, `trivy`, `actionlint`, `zizmor`. Todo lo de abajo funciona con `grep`.
Cubre CONT-*, CI-* y los puntos de SEC, RED y DEP que viven en estos archivos.

## Archivos clave
- `Dockerfile*`, `.dockerignore`, `compose*.yml` (separar el de desarrollo del de producción).
- `.github/workflows/*.yml`, `.github/dependabot.yml`, `CODEOWNERS`.
- Reverse proxy si está en el repo: `Caddyfile`, `nginx.conf`, `traefik.yml`.

## Comandos por punto

```bash
DF=$(git ls-files | grep -E '(^|/)Dockerfile[^/]*$'); DC=$(git ls-files | grep -E '(^|/)(docker-)?compose[^/]*\.ya?ml$'); WF=$(git ls-files '.github/workflows/*.yml' '.github/workflows/*.yaml')
# CONT-1 usuario
for f in $DF; do echo "$f: $(grep -cE '^\s*USER\s+' $f) USER, último: $(grep -E '^\s*USER' $f | tail -1)"; done
grep -nE 'privileged:|user:\s*"?root|docker\.sock|cap_add' $DC 2>/dev/null
# CONT-2 imagen base y multi-stage
grep -nE '^\s*FROM' $DF
# CONT-3 secretos en imagen y contexto
grep -nE '^\s*(ENV|ARG)\s+[A-Z_]*(PASS|SECRET|TOKEN|KEY)[A-Z_]*' $DF | cut -d: -f1,2
grep -nE '^\s*(COPY|ADD)\s+\.\s' $DF; for f in $DF; do d=$(dirname $f); [ -f $d/.dockerignore ] && echo "$d/.dockerignore OK" || echo "$d: SIN .dockerignore"; done
# CONT-4 escaneo de imagen
grep -nE 'trivy|grype|docker scout|snyk container' $WF
# CONT-5 / RED-5 runtime y puertos
grep -nE '^\s{2}[a-z0-9_-]+:$|ports:|^\s*-\s*"?([0-9.]+:)?[0-9]+:[0-9]+|mem_limit|deploy:|resources:|read_only|cap_drop|no-new-privileges|healthcheck|restart:|network_mode' $DC 2>/dev/null
# SEC-1 secretos en compose y workflows (solo archivo:línea)
grep -nE '(PASSWORD|SECRET|TOKEN|KEY)[A-Z_]*\s*[:=]\s*[^$ {][^ ]{5,}' $DC $WF 2>/dev/null | cut -d: -f1,2
# RED-1 / RED-2 reverse proxy
git ls-files | grep -iE 'caddyfile|nginx.*\.conf|traefik' | xargs -r grep -nE 'tls|ssl|listen|header|Strict-Transport|X-Content-Type|Content-Security|redir|return 301'
# CI-1 permisos
for f in $WF; do grep -q '^permissions:' $f && echo "$f: permissions global OK" || echo "$f: SIN permissions global"; done
grep -nE 'permissions:|write-all|contents:\s*write|id-token:\s*write|packages:\s*write' $WF
# CI-2 actions fijadas
grep -nE 'uses:\s*[^ ]+@' $WF | grep -vE '@[0-9a-f]{40}' | grep -vE 'uses:\s*(actions|github)/'   # terceros sin SHA
grep -nE 'curl[^|]*\|\s*(ba)?sh|wget[^|]*\|\s*(ba)?sh' $WF
# CI-3 PPE / inyección
grep -nE 'pull_request_target|workflow_run' $WF
grep -nE 'run:.*\$\{\{\s*github\.(event\.(issue|pull_request|comment|review|head_commit|commits)|head_ref)' $WF
grep -nE '^\s*run:\s*\|' -A15 $WF | grep -E '\$\{\{\s*github\.(event|head_ref)'
# CI-4 secretos y environments
grep -nE 'secrets\.[A-Z_]+|environment:|set -x|echo .*secrets\.' $WF
# CI-5 controles automáticos
grep -nE 'gitleaks|trufflehog|secret|npm audit|pip-audit|dependency-check|osv|trivy|codeql|semgrep|test' $WF | cut -c1-160
grep -nE 'continue-on-error:\s*true' $WF
# CI-6 disparadores del deploy
grep -nE '^on:|branches:|tags:|workflow_dispatch|needs:' $WF
# DEP-3 dependabot cubre todo
grep -nE 'package-ecosystem|directory' .github/dependabot.yml 2>/dev/null
```

Qué mirar:
- **CONT-1:** el último `USER` de la etapa final no es `root`; si la imagen base ya corre sin root (distroless `nonroot`,
  algunas oficiales), anotarlo como OK con esa evidencia.
- **CONT-5/RED-5:** en el compose de **producción**, la base y la cache no tienen `ports:` (o solo `127.0.0.1:`).
  El compose de desarrollo puede publicar puertos: no es hallazgo.
- **CI-1:** sin `permissions:` el token toma el default del repo/org (que puede ser de escritura): Hallazgo Media.
- **CI-2:** `actions/*` por tag mayor es aceptable (Baja); terceros sin SHA es Media.
- **CI-3:** cualquier `${{ github.event.* }}` con texto controlado por un usuario dentro de `run:` es Alta.
- **CI-6:** el job de deploy corre solo en `main` (o tags) y depende (`needs:`) del job de tests.
  Protección de rama y reviews no se ven desde el repo: Info "verificar en Settings → Branches".

Verificación después de arreglar: `docker build` del Dockerfile tocado (si hay Docker) y, si está, `actionlint`.

## Arreglos chicos típicos
- CI-1: `permissions: { contents: read }` al principio del workflow y permisos extra solo en el job que los pide.
- CONT-1: `RUN addgroup --system app && adduser --system --ingroup app app` + `USER app` (ajustar a la distro).
- CONT-3/SEC-2: crear `.dockerignore` con `.git`, `.env*`, `node_modules`, `target`, `dist`.
- CI-3: mover `${{ github.event.pull_request.title }}` a `env: TITLE: ...` y usar `"$TITLE"` en el script.
- DEP-3: sumar `github-actions` y `docker` a `dependabot.yml`.

## Falsos positivos frecuentes
- Contraseñas de servicios en el compose de desarrollo o en `services:` de un job de CI (bases efímeras de test).
- `uses: ./.github/actions/...` (actions locales): no se fijan por SHA.
- `ports:` en compose de desarrollo.
