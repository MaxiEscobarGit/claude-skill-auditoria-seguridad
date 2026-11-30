# Búsquedas genéricas (stacks sin pack)

Sirven para cualquier lenguaje. Dan candidatos, no conclusiones: leé siempre el código que
devuelven. En el informe, marcá el componente como "sin pack, búsquedas genéricas".
Todas corren desde la raíz del repo y cortan la salida a `archivo:línea` cuando podría haber secretos.

```bash
X=(':!**/node_modules/**' ':!**/vendor/**' ':!**/dist/**' ':!**/build/**' ':!*.lock' ':!*-lock.json')
```

## SEC · Secretos y configuración
```bash
# SEC-1 archivos sensibles versionados (solo deberían aparecer *.example)
git ls-files | grep -iE '(^|/)\.env($|\.)|\.(pem|key|p12|pfx|jks|keystore)$|id_rsa|credentials' | grep -v example
# SEC-1 literales con pinta de secreto (solo archivo:línea)
git grep -nIiE '(password|passwd|secret|api[_-]?key|token)\s*[:=]\s*["'\''][^"'\''$<{]{6,}' -- "${X[@]}" | cut -d: -f1,2
git grep -nIE 'BEGIN (RSA |EC |OPENSSH )?PRIVATE KEY|AKIA[0-9A-Z]{16}|gh[pousr]_[A-Za-z0-9]{30,}|sk_live_|xox[baprs]-|AIza[0-9A-Za-z_-]{35}' -- "${X[@]}" | cut -d: -f1,2
# SEC-1 historial: gitleaks si está instalado (redacta valores); si no, contar commits con llaves
command -v gitleaks >/dev/null && gitleaks detect --no-banner --redact -v 2>&1 | grep -E 'File|Line|RuleID'
git log --all --format=%h -G'BEGIN (RSA |EC |OPENSSH )?PRIVATE KEY|AKIA[0-9A-Z]{16}' | wc -l
# SEC-2
cat .gitignore .dockerignore 2>/dev/null; git check-ignore -v .env .env.local 2>&1
# SEC-3 lecturas de variables con default literal
git grep -nIE '(getenv|environ\.get|env)\([^)]*,\s*["'\'']|\|\|\s*["'\''][^"'\'' ]{4,}["'\'']' -- "${X[@]}" | cut -d: -f1,2
# SEC-4
git grep -nIiE 'debug\s*[:=]\s*(true|1)|swagger|openapi|graphiql|introspection|pprof|actuator' -- "${X[@]}"
# SEC-5 dónde se carga la clave de firma (después leer largo y origen)
git grep -nIiE 'jwt|hmac|signing.?key|secret.?key' -- "${X[@]}" | cut -d: -f1,2 | head -50
```

## AUTH · Autenticación
```bash
git grep -nIiE 'md5|sha1|sha256|bcrypt|argon2|scrypt|pbkdf2' -- "${X[@]}"          # AUTH-1, mirar cerca de "password"
git grep -nIiE 'rate.?limit|throttl|limiter|attempts?' -- "${X[@]}"                 # AUTH-3
git grep -nIiE 'jwt|verify|decode|algorithm' -- "${X[@]}"                           # AUTH-5, leer la validación
git grep -nIiE 'set-cookie|cookie\(|httponly|samesite|csrf' -- "${X[@]}"            # AUTH-7
git grep -nIiE 'admin|seed|default.?user' -- "${X[@]}" ':!*.md'                     # AUTH-8
```

## AZ · Autorización
```bash
git grep -nIiE 'find.?by.?id|get.?by.?id|where\s+id\s*=|\.get\(id' -- "${X[@]}"    # AZ-2, verificar filtro por dueño
git grep -nIiE 'role|permission|is.?admin|authorize' -- "${X[@]}"                    # AZ-3
git grep -nIE 'req\.body\)|\.update\(.*body|permit!|__all__' -- "${X[@]}"            # AZ-4
git grep -lIiE 'other.?user|another.?user|forbidden|404|403' -- '*test*' '*spec*'   # AZ-5
```

## IN · Entradas
```bash
git grep -nIE '(SELECT|INSERT|UPDATE|DELETE)[^;]*["'\'']\s*\+|f["'\''](SELECT|INSERT|UPDATE|DELETE)' -- "${X[@]}"   # IN-2 SQL
git grep -nIE '\bexec\(|\bsystem\(|popen|shell\s*=\s*True|child_process|Runtime\.getRuntime' -- "${X[@]}"           # IN-2 shell
git grep -nIE '\beval\(|new Function\(|pickle\.loads|yaml\.load\(|unserialize\(|ObjectInputStream|Marshal\.load' -- "${X[@]}"  # IN-3
git grep -nIiE 'max.?size|page.?size|limit|timeout' -- "${X[@]}" | head -60                                         # IN-4
git grep -nIE '(fetch|axios|requests\.(get|post)|urlopen|http\.Get)\(' -- "${X[@]}"                                  # IN-5, ver si la URL viene del usuario
git grep -nIE 'innerHTML|dangerouslySetInnerHTML|v-html|\|\s*safe\b|html_safe|raw\(' -- "${X[@]}"                     # IN-7
git grep -nIiE 'upload|multipart|originalname|filename' -- "${X[@]}"                                                 # IN-8
```

## LOG · Errores y logs
```bash
git grep -nIiE 'stack|traceback|printStackTrace|err\.message|exception' -- "${X[@]}" | grep -iE 'response|res\.|return|send' # LOG-1
git grep -nIiE '(log|logger|console|print)[^;]*(password|token|secret|authorization|cookie)' -- "${X[@]}" | cut -d: -f1,2  # LOG-3
```

## RED · Red y TLS
```bash
git grep -nIE 'http://[a-z0-9]' -- "${X[@]}" ':!*.md' | grep -vE 'localhost|127\.0\.0\.1|0\.0\.0\.0|schemas|xmlns|w3\.org|example' | cut -d: -f1,2  # RED-1
git grep -nIiE 'strict-transport|content-security-policy|x-content-type|frame-ancestors|referrer-policy|helmet|secure_headers' # RED-2
git grep -nIiE 'cors|access-control-allow' -- "${X[@]}"                                                              # RED-3
git grep -nIE 'verify\s*=\s*False|rejectUnauthorized:\s*false|InsecureSkipVerify|TrustAll|NODE_TLS_REJECT_UNAUTHORIZED|VERIFYPEER' -- "${X[@]}"  # RED-4
git ls-files | grep -E 'compose[^/]*\.ya?ml$' | xargs -r grep -nE '^\s*-\s*"?([0-9.]+:)?[0-9]+:[0-9]+'                 # RED-5 puertos publicados
git grep -nIiE 'x-forwarded|trust.?proxy|forwarded' -- "${X[@]}"                                                      # RED-6
```

## CLI · Clientes
```bash
git grep -nIE 'localStorage|sessionStorage|AsyncStorage|SharedPreferences|UserDefaults' -- "${X[@]}"                  # CLI-1
git grep -nIE '(NEXT_PUBLIC|VITE|REACT_APP|EXPO_PUBLIC)_[A-Z_]*(SECRET|KEY|TOKEN)' | cut -d: -f1,2                   # CLI-2
```

## DEP · Dependencias
```bash
git ls-files | grep -E '(lock|\.sum)$|lock\.(json|yaml)$'           # DEP-1, comparar contra los manifiestos
cat .github/dependabot.yml renovate.json .renovaterc* 2>/dev/null    # DEP-3
git grep -nIE 'git\+https|github:|git://|--extra-index-url|--index-url' -- '*requirements*' '*.toml' 'package.json' 'Gemfile' 'composer.json' 'go.mod'  # DEP-5
```
DEP-2: usá la herramienta del ecosistema si está (`govulncheck ./...`, `bundle audit`, `composer audit`,
`cargo audit`, `dotnet list package --vulnerable`, `flutter pub outdated`); si no, `osv-scanner -r .` o
`trivy fs --scanners vuln .`. Si no hay ninguna instalada, Hallazgo Info "no se pudo correr SCA" con el comando sugerido.

## CONT · CI
Usá `docker-github-actions.md`. En GitLab CI aplicá los mismos criterios a `.gitlab-ci.yml`
(jobs de deploy con `rules` sobre ramas protegidas, variables `protected`/`masked`, imágenes fijadas).

## Sin búsqueda genérica
AUTH-2, AUTH-4, AUTH-6, AZ-1, AZ-5, IN-1, IN-6, LOG-2, LOG-4, LOG-5, RED-7, CLI-3 a CLI-7 y DEP-4 se
resuelven leyendo el router y el middleware de auth, los controladores, los tests y la configuración de la plataforma.
