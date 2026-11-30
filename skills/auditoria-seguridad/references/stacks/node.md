# Pack: Node (Express / NestJS / Fastify)

**Se activa con:** `package.json` con `express`, `@nestjs/core`, `fastify` o `koa`.
**Herramientas:** `npm audit` / `pnpm audit` / `yarn npm audit` (vienen con el gestor). Opcional: `npx --yes depcheck`.

## Archivos clave
- Configuración: `.env*`, `src/config/*`, `config/*.{js,ts,json}`, `ConfigModule` en Nest.
- Seguridad: `app.js`/`main.ts`/`server.ts` (middlewares), guards de Nest (`*.guard.ts`), estrategias de Passport.
- Dependencias: `package.json` + `package-lock.json` / `pnpm-lock.yaml` / `yarn.lock`.

## Comandos por punto

```bash
S=(':!**/node_modules/**' ':!**/dist/**' ':!**/*.test.*' ':!**/*.spec.*')
# SEC-3 defaults para secretos
git grep -nE 'process\.env\.[A-Z_]+\s*(\|\||\?\?)\s*["'\''`]' -- "${S[@]}" | cut -d: -f1,2
# SEC-4 debug, docs, errores verbosos
git grep -nE 'SwaggerModule|swagger-ui|graphiql|playground|introspection|errorhandler\(|NODE_ENV' -- "${S[@]}"
# AUTH-1
git grep -nE "bcrypt|argon2|scrypt|pbkdf2|createHash\(['\"](md5|sha1|sha256)" -- "${S[@]}"
# AUTH-3
git grep -nE 'express-rate-limit|rateLimit\(|@nestjs/throttler|ThrottlerGuard|@fastify/rate-limit' -- "${S[@]}"
# AUTH-5 jsonwebtoken / jose: decode vs verify, algoritmos
git grep -nE 'jwt\.(decode|verify|sign)\(|jwtVerify|algorithms\s*:|ignoreExpiration|JwtModule\.register' -- "${S[@]}"
# AUTH-7 cookies y sesión
git grep -nE 'res\.cookie\(|express-session|cookie-session|httpOnly|sameSite|csurf|csrf' -- "${S[@]}"
# AZ-1 rutas y guards
git grep -nE '(router|app)\.(get|post|put|patch|delete)\(' -- "${S[@]}" | wc -l
git grep -nE 'APP_GUARD|useGlobalGuards|@UseGuards|@Public\(|passport\.authenticate|app\.use\(.*auth' -- "${S[@]}"
# AZ-2 acceso por id
git grep -nE 'findById\(|findByPk\(|findOne\(\{\s*(where:\s*\{\s*)?id|findUnique\(\{\s*where:\s*\{\s*id|req\.params\.id' -- "${S[@]}"
# AZ-4 mass assignment
git grep -nE '(create|update|insert|save|assign)\((req\.body|\{\s*\.\.\.req\.body|body\))' -- "${S[@]}"
git grep -nE 'whitelist\s*:\s*true|forbidNonWhitelisted' -- "${S[@]}"          # Nest ValidationPipe
# IN-1 validación
git grep -nE 'ValidationPipe|class-validator|zod|joi|yup|ajv|express-validator|schema:' -- "${S[@]}" | wc -l
# IN-2 SQL/NoSQL/shell
git grep -nE '\.(query|raw|\$queryRawUnsafe|\$executeRawUnsafe)\(\s*[`"'\''].*(\$\{|\+)' -- "${S[@]}"
git grep -nE '\$where|\$regex.*req\.|child_process|exec\(|execSync\(|spawn\(.*shell:\s*true' -- "${S[@]}"
# IN-3
git grep -nE '\beval\(|new Function\(|vm\.run|node-serialize|serialize-javascript|libxmljs.*noent' -- "${S[@]}"
# IN-4 tamaño de body y paginación
git grep -nE "json\(\{[^}]*limit|urlencoded\(\{[^}]*limit|bodyLimit|limit\s*[:=]\s*(req|Number\(req)" -- "${S[@]}"
# IN-5 SSRF
git grep -nE '(fetch|axios(\.(get|post))?|got|request)\(\s*(req\.|url\b|body\.)' -- "${S[@]}"
# IN-7 (si sirve HTML)
git grep -nE 'innerHTML|dangerouslySetInnerHTML|\{\{\{|<%-' -- "${S[@]}"
# IN-8 uploads
git grep -nE 'multer\(|limits\s*:|originalname|formidable|busboy' -- "${S[@]}"
# LOG-1 errores
git grep -nE 'err(or)?\.stack|res\.(status\(\d+\)\.)?(send|json)\(\s*err' -- "${S[@]}"
# LOG-3
git grep -nE 'console\.(log|info|warn|error)|logger\.(info|warn|error|debug)' -- "${S[@]}" | grep -iE 'password|token|secret|authorization|cookie|req\.body|headers' | cut -d: -f1,2
# RED-2 / RED-3 / RED-6
git grep -nE 'helmet|hsts|contentSecurityPolicy' -- "${S[@]}"
git grep -nE "cors\(|enableCors|origin\s*:\s*(true|['\"]\*['\"])|credentials\s*:\s*true|Access-Control-Allow-Origin" -- "${S[@]}"
git grep -nE "trust proxy|trustProxy" -- "${S[@]}"
# RED-4
git grep -nE 'rejectUnauthorized\s*:\s*false|NODE_TLS_REJECT_UNAUTHORIZED' -- "${S[@]}"
# DEP-1 / DEP-2 / DEP-5
ls package-lock.json pnpm-lock.yaml yarn.lock 2>/dev/null
npm audit --omit=dev --audit-level=high      # o: pnpm audit --prod / yarn npm audit --environment production
grep -nE '"(git\+|github:|https?://)' package.json; grep -n '"postinstall"\|"preinstall"' package.json
```

Qué mirar:
- **AZ-1:** en Nest, si hay guard global (`APP_GUARD`) y `@Public()` para las excepciones; en Express, que el
  middleware de auth esté montado antes del router protegido y no ruta por ruta.
- **AZ-2:** cada `findById(req.params.id)` necesita la condición de dueño (`{ id, userId: req.user.id }`).
- **AUTH-5:** `jwt.verify(token, key, { algorithms: ['HS256'] })` (o el que corresponda), nunca solo `jwt.decode`.
- **IN-1/AZ-4:** en Nest, `new ValidationPipe({ whitelist: true, forbidNonWhitelisted: true })` global.
- **LOG-1:** el error handler final (`app.use((err, req, res, next) => …)`) no manda `err.message`/`err.stack` en prod.

Verificación después de arreglar: `npm test` y `npm run build` (o los scripts que defina el `package.json`).

## Arreglos chicos típicos
- RED-2: `app.use(helmet())` (si `helmet` ya está instalado; si no, proponerlo).
- SEC-4: `app.disable('x-powered-by')`.
- IN-4: `express.json({ limit: '100kb' })`.
- RED-6: `app.set('trust proxy', 1)` en vez de `true` cuando hay un solo proxy.

## Falsos positivos frecuentes
- `process.env.PORT || 3000` y otros defaults no secretos.
- `console.log` en scripts de seed o migraciones que no corren en prod.
- Vulnerabilidades de `npm audit` en dependencias de desarrollo (reportarlas aparte, severidad menor).
