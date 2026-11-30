# 08 · Dependencias y cadena de suministro

### DEP-1 · Lockfile versionado y builds reproducibles
- **Revisar:** cada gestor tiene su lockfile en el repo (`package-lock.json`, `pnpm-lock.yaml`, `poetry.lock`,
  `uv.lock`, `go.sum`, `Gemfile.lock`, `composer.lock`, wrapper de Maven/Gradle) y CI instala desde el lock
  (`npm ci`, `--frozen-lockfile`).
- **Por qué:** sin lock, cada build puede traer una versión distinta, incluida una comprometida.
- **Cómo se ve:** `package-lock.json` en `.gitignore`, `npm install` en CI, `requirements.txt` sin versiones.
- **OWASP:** ASVS 15.2.4

### DEP-2 · Sin vulnerabilidades conocidas altas o críticas en runtime
- **Revisar:** el audit del gestor (o un SCA como Trivy/OSV-Scanner) no reporta altas/críticas en dependencias
  de runtime; las de solo desarrollo se reportan aparte con menor severidad.
- **Por qué:** un CVE público en una dependencia es la vulnerabilidad más fácil de explotar: ya viene con exploit.
- **Cómo se ve:** `npm audit --omit=dev` con críticas; un framework varias versiones de parche atrás.
- **OWASP:** ASVS 15.2.1 · MASVS-CODE-3 · API8:2023

### DEP-3 · Actualización automática
- **Revisar:** Dependabot o Renovate configurado para todos los ecosistemas del repo, incluidos GitHub Actions y
  las imágenes Docker; existe un criterio de cuánto se tarda en aplicar un parche.
- **Por qué:** sin automatizar, las dependencias se actualizan solo cuando algo se rompe.
- **Cómo se ve:** `dependabot.yml` que cubre npm pero no `github-actions` ni `docker`.
- **OWASP:** ASVS 15.1.1, 15.2.1

### DEP-4 · Inventario y dependencias sin uso
- **Revisar:** se puede generar un inventario (SBOM) y no hay dependencias declaradas que el código no usa.
- **Por qué:** cada dependencia es superficie de ataque y trabajo de mantenimiento.
- **Cómo se ve:** librerías importadas una vez en un script borrado; dos clientes HTTP para lo mismo.
- **OWASP:** ASVS 15.1.2, 15.2.3

### DEP-5 · Origen de las dependencias
- **Revisar:** todo viene de los registros esperados; nada instalado desde URLs o ramas de git sin fijar commit;
  scripts de instalación (`postinstall`) de dependencias revisados cuando hay paquetes poco conocidos.
- **Por qué:** dependency confusion y typosquatting entran por acá.
- **Cómo se ve:** `"lib": "github:user/repo"`, `pip install git+https://…` sin hash, registros privados sin scope.
- **OWASP:** ASVS 15.2.4 · CICD-SEC-3
