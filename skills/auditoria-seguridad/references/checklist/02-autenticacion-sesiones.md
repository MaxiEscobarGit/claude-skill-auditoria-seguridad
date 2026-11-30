# 02 · Autenticación y sesiones

### AUTH-1 · Contraseñas con una KDF lenta
- **Revisar:** las contraseñas se guardan con bcrypt, scrypt, Argon2id o PBKDF2 con parámetros actuales; nunca
  en claro, cifradas de forma reversible ni con un hash rápido (MD5, SHA-1, SHA-256 sin estirar).
- **Por qué:** cuando se filtra la base, la KDF es lo único que separa al atacante de las contraseñas reales.
- **Cómo se ve:** `sha256(password)`, `md5(...)`, una columna `password` comparada con `==`.
- **OWASP:** ASVS 11.4.2 · API2:2023

### AUTH-2 · Política de contraseñas razonable
- **Revisar:** mínimo 8 caracteres (15 recomendado), se aceptan al menos 64, sin reglas de composición,
  se chequean contra contraseñas comunes o filtradas; cambiar la contraseña pide la actual.
- **Por qué:** largo y lista de prohibidas protegen más que "una mayúscula y un símbolo".
- **Cómo se ve:** `@Size(max = 20)`, regex que exige símbolos, `maxlength` corto en el formulario.
- **OWASP:** ASVS 6.2.1, 6.2.3, 6.2.4, 6.2.5, 6.2.9

### AUTH-3 · Freno a fuerza bruta y credential stuffing
- **Revisar:** login, registro, recuperación y refresh tienen límite de intentos (por cuenta y por IP), con
  respuesta 429 o espera creciente; el límite sobrevive a reinicios o hay varias instancias detrás.
- **Por qué:** sin freno, un diccionario de contraseñas filtradas prueba miles de cuentas por minuto.
- **Cómo se ve:** endpoints de auth sin middleware de rate limit; contadores solo en memoria con varias réplicas.
- **OWASP:** ASVS 6.3.1, 2.4.1 · API2:2023, API4:2023

### AUTH-4 · Sin enumeración de usuarios
- **Revisar:** login, registro y "olvidé mi contraseña" responden igual (mensaje, código y tiempo) exista o no la cuenta.
- **Por qué:** saber qué emails existen es el primer paso de un ataque dirigido.
- **Cómo se ve:** "usuario no encontrado" vs "contraseña incorrecta"; el login vuelve más rápido si el usuario no existe
  (no se calcula el hash).
- **OWASP:** ASVS 6.3.8 · API2:2023

### AUTH-5 · Tokens validados del todo
- **Revisar:** los tokens autocontenidos (JWT, PASETO) se verifican por firma con un algoritmo fijo en allowlist
  (nunca `none` ni el que diga el header), se chequea `exp`/`nbf` y, si aplica, `aud` e `iss`.
  Access tokens de vida corta.
- **Por qué:** un JWT decodificado pero no verificado es un formulario que el cliente completa como quiere.
- **Cómo se ve:** `jwt.decode(token, options={"verify_signature": False})`, `jsonwebtoken.decode()` en vez de `verify()`,
  `algorithms` sin fijar, access tokens de días.
- **OWASP:** ASVS 9.1.1, 9.1.2, 9.2.1, 9.2.3 · API2:2023

### AUTH-6 · Ciclo de vida de la sesión
- **Revisar:** se emite token nuevo al autenticarse; el logout invalida del lado del servidor; los refresh tokens
  rotan en cada uso, detectan reuso, tienen expiración absoluta y se guardan hasheados; borrar o deshabilitar una
  cuenta cierra sus sesiones; cambiar la contraseña ofrece cerrar las demás.
- **Por qué:** un refresh token robado sin rotación ni revocación es acceso permanente.
- **Cómo se ve:** logout que solo borra el token del cliente; refresh tokens eternos y en claro en la base.
- **OWASP:** ASVS 7.2.4, 7.3.2, 7.4.1, 7.4.2, 7.4.3 (y 10.4.5, 10.4.8 si actuás como servidor OAuth)

### AUTH-7 · Cookies y CSRF (si la sesión viaja en cookies)
- **Revisar:** cookies de sesión con `Secure`, `HttpOnly`, `SameSite` y prefijo `__Host-`; si la auth es por cookie,
  hay protección CSRF (token, o `SameSite` + verificación de `Origin` y métodos no seguros solo por POST/PUT/DELETE).
- **Por qué:** sin `HttpOnly` un XSS se lleva la sesión; sin CSRF otro sitio opera en nombre del usuario.
- **Cómo se ve:** `csrf().disable()` con login por cookie; `res.cookie('sid', v)` sin opciones; cambios de estado por GET.
- **OWASP:** ASVS 3.3.1, 3.3.2, 3.3.3, 3.3.4, 3.5.1, 3.5.3 · N/A si la API usa solo `Authorization: Bearer`

### AUTH-8 · Sin cuentas por defecto ni caminos de entrada ocultos
- **Revisar:** no hay usuarios semilla con contraseñas conocidas en prod (`admin/admin`), ni backdoors de test,
  ni endpoints de auth alternativos sin documentar (login "legacy", API keys de debug).
- **Por qué:** es lo primero que prueba un scanner.
- **Cómo se ve:** migraciones o seeds que crean `admin` con password fija; `if (user == "test") return ok`.
- **OWASP:** ASVS 6.3.2, 6.3.4 · API2:2023, API9:2023
