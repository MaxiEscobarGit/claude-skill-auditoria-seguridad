# Pack: Python (Django / FastAPI / Flask)

**Se activa con:** `requirements*.txt`, `pyproject.toml` o `Pipfile` con `django`, `fastapi` o `flask`.
**Herramientas:** `pip-audit` (`pipx run pip-audit` o `uvx pip-audit`) si hay red; `bandit` opcional.
Si no se pueden correr, DEP-2 queda como Info con el comando.

## Archivos clave
- Configuración: Django `settings.py` / `settings/{base,prod}.py`; FastAPI `core/config.py` (pydantic-settings);
  Flask `config.py`, `app.config`.
- Seguridad: Django `MIDDLEWARE`, `REST_FRAMEWORK`, permisos DRF; FastAPI dependencias `Depends(get_current_user)`,
  `security.py`; Flask-Login / extensiones JWT.
- Dependencias: `requirements*.txt` (con `==` o hashes), `poetry.lock`, `uv.lock`, `Pipfile.lock`.

## Comandos por punto

```bash
P=(':!**/.venv/**' ':!**/venv/**' ':!**/migrations/**' ':!**/node_modules/**')
# SEC-1 / SEC-3 secretos y defaults
git grep -nE 'SECRET_KEY\s*=|os\.(environ\.get|getenv)\([^)]*,\s*["'\'']' -- '*.py' "${P[@]}" | cut -d: -f1,2
git grep -nE ':\s*str\s*=\s*["'\''][^"'\'']{6,}' -- '*config*.py' '*settings*.py' | cut -d: -f1,2   # defaults en pydantic-settings
# SEC-4 debug, docs, admin
git grep -nE 'DEBUG\s*=|debug\s*=\s*True|ALLOWED_HOSTS|docs_url|redoc_url|openapi_url|admin\.site\.urls|app\.run\(' -- '*.py' "${P[@]}"
# AUTH-1
git grep -nE 'PASSWORD_HASHERS|passlib|CryptContext|bcrypt|argon2|hashlib\.(md5|sha1|sha256)' -- '*.py' "${P[@]}"
# AUTH-2
git grep -nE 'AUTH_PASSWORD_VALIDATORS|min_length|max_length' -- '*.py' "${P[@]}" | grep -iE 'password|AUTH_PASSWORD'
# AUTH-3
git grep -nE 'slowapi|Limiter|django-axes|ratelimit|throttle|DEFAULT_THROTTLE' -- '*.py' "${P[@]}"
# AUTH-5 PyJWT / python-jose / authlib
git grep -nE 'jwt\.decode\(|algorithms\s*=|verify_signature|options\s*=\s*\{|ACCESS_TOKEN_EXPIRE' -- '*.py' "${P[@]}"
# AUTH-7 cookies y CSRF
git grep -nE 'SESSION_COOKIE_(SECURE|HTTPONLY|SAMESITE)|CSRF_COOKIE_SECURE|csrf_exempt|set_cookie\(' -- '*.py' "${P[@]}"
# AZ-1 permisos por defecto
git grep -nE 'DEFAULT_PERMISSION_CLASSES|AllowAny|permission_classes|Depends\((get_current|current_user)|login_required' -- '*.py' "${P[@]}"
# AZ-2 acceso por id
git grep -nE '\.get\((pk|id)=|get_object_or_404\(|session\.get\(|\.filter\(.*id\s*==' -- '*.py' "${P[@]}"
git grep -nE 'def get_queryset' -- '*.py' "${P[@]}"
# AZ-4 serializers y modelos de entrada/salida
git grep -nE "fields\s*=\s*['\"]__all__['\"]|exclude\s*=|response_model|\*\*(request\.|payload|data)\b|model_dump\(\)" -- '*.py' "${P[@]}"
# IN-2 SQL y shell
git grep -nE '\.(execute|raw|extra)\(\s*f?["'\''].*(\{|%s?["'\'']\s*%|\+)|text\(\s*f["'\'']' -- '*.py' "${P[@]}"
git grep -nE 'subprocess\.[a-z_]+\(.*shell\s*=\s*True|os\.system\(|os\.popen\(' -- '*.py' "${P[@]}"
# IN-3
git grep -nE 'pickle\.loads?|yaml\.load\(|eval\(|exec\(|render_template_string\(|mark_safe\(|lxml\.etree\.(parse|fromstring)' -- '*.py' "${P[@]}" | grep -v SafeLoader
# IN-4
git grep -nE 'DATA_UPLOAD_MAX_MEMORY_SIZE|FILE_UPLOAD_MAX|MAX_CONTENT_LENGTH|PAGE_SIZE|le\s*=\s*[0-9]+|limit:\s*int|timeout\s*=' -- '*.py' "${P[@]}"
# IN-5 SSRF
git grep -nE '(requests|httpx)\.(get|post|request)\(|urlopen\(' -- '*.py' "${P[@]}"
# IN-7 templates
git grep -nE '\|\s*safe|autoescape\s+off|Markup\(' -- '*.html' '*.py' "${P[@]}"
# LOG-1
git grep -nE 'exception_handler|@app\.exception_handler|errorhandler\(|traceback\.(format_exc|print_exc)|DEBUG_PROPAGATE' -- '*.py' "${P[@]}"
# LOG-3
git grep -nE '(logger|logging|log)\.(debug|info|warning|error|exception)\(|print\(' -- '*.py' "${P[@]}" | grep -iE 'password|token|secret|authorization|email' | cut -d: -f1,2
# RED-2 / RED-3 / RED-6
git grep -nE 'SECURE_(HSTS_SECONDS|SSL_REDIRECT|CONTENT_TYPE_NOSNIFF|PROXY_SSL_HEADER|REFERRER_POLICY)|X_FRAME_OPTIONS|secure\.|Talisman' -- '*.py' "${P[@]}"
git grep -nE 'CORS_ALLOW_ALL_ORIGINS|CORS_ALLOWED_ORIGINS|CORSMiddleware|allow_origins|allow_credentials|flask_cors' -- '*.py' "${P[@]}"
git grep -nE 'ProxyHeadersMiddleware|forwarded_allow_ips|proxy_headers|ProxyFix|USE_X_FORWARDED' -- '*.py' "${P[@]}" '*.sh' 'Dockerfile*'
# RED-4
git grep -nE 'verify\s*=\s*False|ssl\._create_unverified_context|CERT_NONE' -- '*.py' "${P[@]}"
# DEP-1 / DEP-2
ls poetry.lock uv.lock Pipfile.lock 2>/dev/null; grep -cvE '==|^\s*#|^\s*$|^-' requirements*.txt 2>/dev/null   # líneas sin pin
pip-audit -r requirements.txt 2>/dev/null || uvx pip-audit 2>/dev/null   # según el gestor; si no hay red, Info
```

Qué mirar:
- **AZ-1:** DRF con `DEFAULT_PERMISSION_CLASSES = [IsAuthenticated]`; en FastAPI, que cada router protegido tenga
  `dependencies=[Depends(...)]` o que cada endpoint reciba el usuario actual.
- **AZ-2:** `get_queryset` filtrado por `request.user`; en FastAPI/SQLModel, después de `session.get(Model, id)`
  comparar `obj.owner_id == current_user.id` (o el chequeo de superusuario explícito).
- **AUTH-5:** `jwt.decode(token, key, algorithms=["HS256"])` con lista fija y sin `verify_signature: False`.
- **SEC-3/SEC-4:** `DEBUG` y `SECRET_KEY` leídos de entorno, sin default en prod; docs de FastAPI apagadas en prod
  si no son públicas a propósito (`docs_url=None`, `openapi_url=None`).

Verificación después de arreglar: `pytest` (o el script de tests del repo) y `python -m compileall -q .`.

## Arreglos chicos típicos
- SEC-4: `openapi_url=None if ENVIRONMENT == "production" else "/openapi.json"` (FastAPI) o `DEBUG = env.bool(...)` sin default `True`.
- RED-2 (Django): `SECURE_HSTS_SECONDS`, `SECURE_CONTENT_TYPE_NOSNIFF = True`, `SESSION_COOKIE_SECURE = True`.
- RED-3: reemplazar `allow_origins=["*"]` por la lista de la configuración.

## Falsos positivos frecuentes
- `SECRET_KEY` en `settings/test.py` o `conftest.py`.
- `print()` en scripts de management o migraciones.
- `session.get(Model, id)` en endpoints que solo usa un superusuario y ya verificaron el rol.
