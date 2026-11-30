# 10 · CI/CD

Además del ASVS se cita el OWASP Top 10 CI/CD Security Risks (CICD-SEC-1 a 10). Todo el bloque es N/A si no hay pipelines.

### CI-1 · Permisos mínimos del token del pipeline
- **Revisar:** cada workflow declara `permissions:` explícito (por defecto `contents: read`) y solo sube permisos en
  el job que los necesita; tokens de deploy acotados a un environment.
- **Por qué:** si un paso se compromete, hereda todo lo que el token puede hacer en el repo.
- **Cómo se ve:** workflows sin `permissions:` (depende de la configuración del repo/org), `permissions: write-all`.
- **OWASP:** CICD-SEC-2, CICD-SEC-5 · ASVS 13.3.2

### CI-2 · Actions y herramientas de terceros fijadas
- **Revisar:** actions de terceros fijadas por SHA de commit completo (las oficiales `actions/*` al menos por versión),
  herramientas descargadas con versión y checksum, y Dependabot cubre `github-actions`.
- **Por qué:** un tag (`@v3`, `@master`) se puede mover a código malicioso; pasó con actions populares.
- **Cómo se ve:** `uses: alguien/action@master`, `curl … | sh` sin versión.
- **OWASP:** CICD-SEC-3, CICD-SEC-8 · ASVS 15.2.4

### CI-3 · Sin ejecución de código no confiable con privilegios
- **Revisar:** `pull_request_target` y `workflow_run` no hacen checkout ni ejecutan código del PR con secretos;
  `${{ github.event.* }}` (títulos, ramas, bodies) no se interpola directo en `run:` (pasarlo por `env:`).
- **Por qué:** es inyección de comandos en el pipeline (Poisoned Pipeline Execution).
- **Cómo se ve:** `run: echo "${{ github.event.pull_request.title }}"`; `pull_request_target` + `actions/checkout` del head del PR.
- **OWASP:** CICD-SEC-4 · ASVS 1.2.5

### CI-4 · Higiene de secretos en el pipeline
- **Revisar:** los secretos están en el secret store del CI, scoped a environments; el deploy a prod requiere un
  environment con reglas (aprobación o rama protegida); nunca se imprimen ni se escriben en artefactos.
- **Por qué:** los logs de CI suelen ser visibles para más gente que los secretos.
- **Cómo se ve:** `echo $TOKEN`, `set -x` con secretos en variables, secretos de prod disponibles en cualquier rama.
- **OWASP:** CICD-SEC-6 · ASVS 13.3.1, 13.3.2

### CI-5 · Controles de seguridad automáticos
- **Revisar:** en cada PR corren tests, escaneo de secretos (gitleaks, trufflehog o el nativo de la plataforma), SCA
  de dependencias y, si hay imágenes, escaneo de imagen; los fallos bloquean el merge.
- **Por qué:** lo que no se automatiza se deja de hacer.
- **Cómo se ve:** CI que solo compila; escaneos con `continue-on-error: true`.
- **OWASP:** CICD-SEC-1, CICD-SEC-10 · ASVS 15.2.1

### CI-6 · Flujo de deploy controlado
- **Revisar:** a producción se llega solo desde la rama principal protegida (review obligatorio, sin push directo) y
  con el artefacto construido y probado en CI, no compilado a mano en el servidor.
- **Por qué:** si cualquiera puede pushear a la rama que deploya, la revisión de código es opcional.
- **Cómo se ve:** deploy disparado por cualquier rama; `git pull && build` en el servidor de producción.
- **OWASP:** CICD-SEC-1, CICD-SEC-9 · ASVS 15.2.4
