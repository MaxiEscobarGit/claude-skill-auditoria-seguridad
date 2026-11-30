# Pack: Spring Boot (Java / Kotlin)

**Se activa con:** `pom.xml` o `build.gradle(.kts)` con `spring-boot`.
**Herramientas:** `./mvnw` / `./gradlew` del repo. SCA con OWASP Dependency-Check o `trivy fs` si están;
si no, comparar versiones contra los avisos de seguridad de Spring y dejarlo como Info.

## Archivos clave
- Configuración: `src/main/resources/application*.{properties,yml}` (perfiles `dev`, `prod`, `test`).
- Seguridad: la clase con `@EnableWebSecurity` / bean `SecurityFilterChain`, filtros `OncePerRequestFilter`,
  `@ControllerAdvice`.
- Dependencias: `pom.xml` + `mvnw`, o `build.gradle(.kts)` + `gradle/wrapper` (+ `gradle.lockfile` si hay locking).

## Comandos por punto

```bash
R=src/main/resources; J=src/main
# SEC-1 / SEC-3 secretos y defaults en la config (solo archivo:línea)
grep -nE '(password|secret|key|token)[^=:]*[=:]' $R/application*.{properties,yml,yaml} 2>/dev/null | cut -d: -f1,2
grep -nE '\$\{[A-Z_]+:[^}]+\}' $R/application-prod*.{properties,yml,yaml} 2>/dev/null   # defaults en prod: deberían no existir para secretos
grep -rn '@Value("\${[^}]*:[^}]' $J --include=*.java --include=*.kt | cut -d: -f1,2      # defaults en @Value
# SEC-4 actuator, swagger, devtools
grep -nE 'management\.endpoints|exposure|show-details|springdoc|swagger' $R/application*.* 2>/dev/null
grep -nE 'spring-boot-devtools|h2console|spring\.h2\.console' pom.xml build.gradle* $R/application*.* 2>/dev/null
# AUTH-1 encoder de contraseñas
grep -rnE 'PasswordEncoder|BCrypt|Argon2|Pbkdf2|NoOpPasswordEncoder|MessageDigest' $J
# AUTH-5 validación de JWT (jjwt, nimbus, spring-security-oauth2-resource-server)
grep -rnE 'parseClaimsJws|parseSignedClaims|verifyWith|setSigningKey|NimbusJwtDecoder|JwtDecoder|parseUnsecured|\.decode\(' $J
# AUTH-7 / AZ-1 cadena de seguridad
grep -rnE 'csrf|permitAll|anyRequest|authenticated\(\)|hasRole|hasAuthority|sessionCreationPolicy' $J
# AZ-2 accesos por id sin usuario: repositorios y servicios
grep -rnE 'findById\(|getReferenceById\(|deleteById\(|existsById\(' $J
grep -rnE 'findBy[A-Za-z]*And(User|Owner|Tenant)' $J | wc -l                              # métodos con dueño
# AZ-3 seguridad por método
grep -rnE '@PreAuthorize|@Secured|@RolesAllowed|EnableMethodSecurity' $J
# AZ-4 entidades usadas como request/response
grep -rnE '@RequestBody\s+[A-Z][A-Za-z]*\b' $J | grep -vE 'Request|Dto|DTO|Command|Form'
# IN-1 controllers sin @Valid
grep -rlE '@RestController' $J | xargs grep -L '@Valid'
# IN-2 SQL nativo y concatenación
grep -rnE 'nativeQuery\s*=\s*true|createNativeQuery|JdbcTemplate|createQuery\(' $J
grep -rnE '"\s*(SELECT|select|WHERE|where|ORDER BY)[^"]*"\s*\+' $J
# IN-3 SpEL, deserialización, XML
grep -rnE 'SpelExpressionParser|ObjectInputStream|enableDefaultTyping|activateDefaultTyping|DocumentBuilderFactory|XMLInputFactory|SAXParserFactory' $J
# IN-4 límites
grep -nE 'max-file-size|max-request-size|max-http-request-header-size|connect-timeout|read-timeout' $R/application*.*
grep -rnE 'PageRequest\.of|Pageable|@Max\(|@Size\(' $J | head -40
# IN-6 dinero y transacciones
grep -rnE '\b(double|float|Double|Float)\b\s+\w*(amount|price|total|balance|monto)' -i $J
grep -rnE '@Transactional' $J | wc -l
# LOG-1 errores
grep -nE 'server\.error\.(include-stacktrace|include-message|include-exception|include-binding-errors)' $R/application*.*
grep -rnE '@(Rest)?ControllerAdvice|@ExceptionHandler\((Exception|Throwable|RuntimeException)' $J
# LOG-3 logs con datos sensibles
grep -rnE 'log(ger)?\.(trace|debug|info|warn|error)\(' $J | grep -iE 'password|token|secret|authorization|email|body' | cut -d: -f1,2
grep -rnE 'printStackTrace\(\)|System\.out\.print' $J
# RED-2 / RED-3 cabeceras y CORS
grep -rnE 'headers\(|hsts|contentSecurityPolicy|frameOptions|CorsConfiguration|allowedOrigin|allowCredentials|@CrossOrigin' $J
# RED-4 TLS desactivado en clientes
grep -rnE 'TrustAllStrategy|NoopHostnameVerifier|InsecureTrustManagerFactory|X509TrustManager|setHostnameVerifier' $J
# RED-6 proxy
grep -nE 'forward-headers-strategy|remote-ip-header|RemoteIpValve' $R/application*.*
```

Qué mirar (lo que el grep no resuelve solo):
- **AZ-1:** que `anyRequest()` sea `authenticated()` (o `denyAll()`) y la lista de `permitAll` sea corta y explícita.
- **AZ-2:** por cada `findById` en un servicio que atiende a un usuario, que después se compare el dueño
  o que la consulta sea `findByIdAndUserId`. El `userId` tiene que salir del `SecurityContext`, no de `@RequestParam`.
- **AUTH-5:** la clave sale de config, el algoritmo está fijo (`Jwts.SIG.HS256`/`verifyWith(key)`) y se llama a
  `parseSignedClaims`, nunca a `parseUnsecuredClaims`.
- **AUTH-7:** `csrf().disable()` es correcto solo si la API no usa cookies de sesión.
- **AZ-5:** `src/test` con `@SpringBootTest`/`MockMvc` que use dos usuarios distintos.
- **LOG-1:** un `@ExceptionHandler(Exception.class)` que devuelva un cuerpo genérico.

Verificación después de arreglar: `./mvnw -q verify` o `./gradlew check`.

## Arreglos chicos típicos
- LOG-1: `server.error.include-stacktrace=never` y `server.error.include-message=never` en el perfil prod.
- SEC-4: `management.endpoints.web.exposure.include=health` y `management.endpoint.health.show-details=never`;
  `springdoc.api-docs.enabled=false` y `springdoc.swagger-ui.enabled=false` en prod.
- RED-6: `server.forward-headers-strategy=native` (o `framework`) cuando hay reverse proxy.
- IN-4: `spring.servlet.multipart.max-file-size` / `max-request-size` explícitos.

## Falsos positivos frecuentes
- `findById` en jobs internos o en servicios de admin que ya verificaron rol.
- `csrf().disable()` en APIs stateless con Bearer.
- Contraseñas en `application-test.properties` o Testcontainers: OK si son solo de test y no se reutilizan.
