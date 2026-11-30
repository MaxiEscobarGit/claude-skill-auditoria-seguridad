> Informe generado por la skill en una corrida real con `claude -p "Revisá la seguridad de este proyecto…"`
> sobre [spring-projects/spring-petclinic](https://github.com/spring-projects/spring-petclinic) (commit 6b2ad3e).
> Los arreglos se aplicaron solo en una copia local; no se envió nada al proyecto. Texto sin editar.

# Auditoría de seguridad — spring-petclinic (2026-11-30, commit 6b2ad3e)

> Contexto: Spring PetClinic es una aplicación de ejemplo. No tiene usuarios, login ni roles: es su diseño,
> no un descuido. Aun así, la severidad se asigna como si se desplegara con datos reales, porque así lo pide
> el checklist. Si el proyecto queda solo como demo local, la mayoría de los hallazgos de autenticación bajan de prioridad.

## Stack detectado
- Backend web (Thymeleaf, renderizado en el servidor): Java 17 + Spring Boot 4.2.0 (Maven y Gradle) → pack `stacks/spring-boot.md`
- `docker-compose.yml` (bases MySQL/Postgres de desarrollo), `.devcontainer/Dockerfile` (Gitpod), `k8s/*.yml`, `.github/workflows/*.yml` → pack `stacks/docker-github-actions.md`
- Manifiestos de Kubernetes: sin pack propio → criterios de CONT-*/RED-* aplicados a mano (búsquedas genéricas)

## Resultado
| ID | Punto | Estado | Severidad | Evidencia / detalle |
|----|-------|--------|-----------|---------------------|
| SEC-1 | Sin secretos versionados | Hallazgo | Baja | Solo hay credenciales de demo, conocidas y públicas: `k8s/db.yml:14` (Secret con contraseña en el manifiesto), `docker-compose.yml:7,10,19` y los valores por defecto de `application-mysql.properties:5` y `application-postgres.properties:5`. No hay llaves, tokens ni `.env` en el historial (`git log --all --diff-filter=A --name-only` sin `.pem/.key/.jks/.p12/.env`). Hay que tratarlas como públicas y no reutilizarlas fuera de la demo |
| SEC-2 | Archivos sensibles ignorados | Hallazgo → **Arreglado** | Baja | `.gitignore` no cubría `.env*`, `*.pem`, `*.key`, `*.jks`, `*.p12`. No hay Dockerfile que haga `COPY .` (`.dockerignore` no aplica) |
| SEC-3 | Producción falla cerrada si falta config | Hallazgo | Media | `application-mysql.properties:5` y `application-postgres.properties:5`: `${MYSQL_PASS:…}` / `${POSTGRES_PASS:…}` traen una contraseña por defecto. Lo mismo pasa con la URL y el usuario (líneas 3-4). Si falta la variable de entorno, la app arranca con la clave de demo |
| SEC-4 | Debug/monitoreo apagado o protegido | Hallazgo → **Arreglado** | Alta | `application.properties:21` tenía `management.endpoints.web.exposure.include=*` sin autenticación: publicaba `/actuator/heapdump` (volcado de memoria con datos y credenciales de la base), `env`, `threaddump`, `loggers` (modificable por POST), `mappings`, etc. Ahora expone solo `health,info`. `devtools` es `optional`/`developmentOnly`, no entra en el jar (la consola H2 queda apagada) |
| SEC-5 | Secretos fuertes y rotables | N/A | — | No hay claves de firma, JWT ni HMAC |
| AUTH-1 | Contraseñas con KDF lenta | N/A | — | No hay usuarios ni contraseñas (`grep PasswordEncoder\|BCrypt` sin resultados) |
| AUTH-2 | Política de contraseñas | N/A | — | No hay contraseñas de usuario |
| AUTH-3 | Freno a fuerza bruta | N/A | — | No hay login |
| AUTH-4 | Sin enumeración de usuarios | N/A | — | No hay login ni registro |
| AUTH-5 | Tokens validados | N/A | — | No hay tokens |
| AUTH-6 | Ciclo de vida de sesión | N/A | — | La sesión HTTP solo guarda el idioma (`WebConfiguration.java`, `SessionLocaleResolver`) |
| AUTH-7 | Cookies y CSRF | Hallazgo | Media | Formularios POST que cambian estado (`owners/createOrUpdateOwnerForm.html:8`, `pets/createOrUpdatePetForm.html:11`, `pets/createOrUpdateVisitForm.html:30`) sin token CSRF: no está Spring Security. Hoy el impacto es bajo porque no hay autenticación (ver AZ-1), pero apenas se agregue login por cookie pasa a ser Alta. Spring Security trae CSRF activado por defecto |
| AUTH-8 | Sin cuentas por defecto ni backdoors | OK | — | No hay usuarios semilla de aplicación. `/oups` (`CrashController.java:31`) es un endpoint de demo que lanza una excepción; no da acceso (ver LOG-1) |
| AZ-1 | Denegar por defecto | Hallazgo | Crítica (si se despliega con datos reales) | No hay `spring-boot-starter-security` en `pom.xml`/`build.gradle` ni `SecurityFilterChain`. Cualquiera puede leer, crear y editar dueños (con dirección y teléfono), mascotas y visitas: `/owners`, `/owners/{id}/edit`, `/owners/{id}/pets/**`. Es intencional en la demo |
| AZ-2 | Filtrado por dueño (IDOR/BOLA) | N/A | — | No existe el concepto de usuario autenticado. La relación dueño→mascota sí se respeta: `owner.getPet(petId)` (`PetController.java:86`, `VisitController.java:70`) solo resuelve mascotas del dueño del path |
| AZ-3 | Funciones privilegiadas en el servidor | N/A | — | No hay funciones de admin. Actuator era la única superficie privilegiada (ver SEC-4) |
| AZ-4 | Mass assignment / sobreexposición | Hallazgo | Baja | Las entidades JPA se bindean directo (`@Valid Owner owner`, `OwnerController.java:78,154`). `setDisallowedFields("id", "*.id")` bloquea los IDs (`OwnerController.java:61`, `PetController.java:91,97`, `VisitController.java:53`), pero el formulario de dueño acepta campos anidados como `pets[0].name`. Salida: `/vets` (`VetController.java:82`) serializa la entidad `Vet` completa, sin campos sensibles hoy |
| AZ-5 | Tests de aislamiento | N/A | — | No hay usuarios |
| IN-1 | Validación en el servidor | OK | — | `@Valid` en todos los POST (`OwnerController.java:78,154`, `PetController.java:108,145`, `VisitController.java:98`); `@NotBlank`, `@Size`, `@Pattern("\\d{10}")` en `Owner.java:54-64`, `Person.java:32,37`, `Visit.java:44`; `PetValidator` |
| IN-2 | Consultas parametrizadas | OK | — | Solo Spring Data derivado y un `@Query` JPQL constante (`PetTypeRepository.java:36`). No hay concatenación de SQL ni ejecución de comandos |
| IN-3 | Sin ejecución dinámica / deserialización | OK | — | Sin `SpelExpressionParser`, `ObjectInputStream`, default typing ni parsers XML en `src/main` |
| IN-4 | Límites de recursos | OK | — | Paginación fija de 5 (`OwnerController.java:142`, `VetController.java:66`); sin uploads; los límites de Tomcat quedan por defecto. No hay rate limit (Info: lo cubre el proxy, si existe) |
| IN-5 | SSRF / APIs de terceros | N/A | — | No hay clientes HTTP salientes (`RestTemplate`/`WebClient`/`HttpClient` sin resultados) |
| IN-6 | Lógica de negocio | OK | — | No hay dinero ni cupos. Los nombres duplicados de mascota están cubiertos por una constraint y su manejo (`PetController.java` + `PetClinicConcurrencyTests`); las fechas de visita se validan como futuras (`VisitController.java:100`) |
| IN-7 | XSS | OK | — | Thymeleaf escapa por defecto. Sin `th:utext` ni `innerHTML` en `src/main/resources/templates`. No hay CSP (ver RED-2) |
| IN-8 | Archivos subidos | N/A | — | No hay uploads |
| LOG-1 | Errores genéricos | OK | — | `spring.web.error.include-message` y `include-stacktrace` quedan en el default `never` (solo el test los cambia: `CrashControllerIntegrationTests.java:46`); `error.html` muestra un texto genérico por estado. Nota Baja: `/oups` existe en producción solo para demostrar errores |
| LOG-2 | Handler de último recurso | OK | — | Las excepciones no previstas caen en el `/error` de Boot con `templates/error.html` |
| LOG-3 | Logs sin secretos/PII | OK | — | No hay llamadas de logging propias en `src/main` (`grep log\.\|System.out\|printStackTrace` sin resultados) |
| LOG-4 | Eventos de seguridad | Hallazgo | Baja | No se registra ningún evento de seguridad (consecuencia de AZ-1). Agregarlo junto con Spring Security |
| LOG-5 | Logs a prueba de inyección | OK | — | No hay logs propios que concatenen input |
| RED-1 | HTTPS | Hallazgo | Media | `k8s/petclinic.yml:7-10`: `Service` `NodePort` en el puerto 80, sin Ingress ni TLS. La app no termina TLS. Verificar en el entorno que haya un balanceador con TLS adelante |
| RED-2 | Cabeceras de seguridad | Hallazgo | Media | No hay HSTS, CSP, `X-Frame-Options`/`frame-ancestors`, `nosniff` ni `Referrer-Policy` (no hay Spring Security ni filtro de cabeceras). Verificar con `curl -sI <url>` en el entorno |
| RED-3 | CORS cerrado | OK | — | No hay `@CrossOrigin` ni `CorsConfiguration`: rige same-origin |
| RED-4 | Clientes validan certificados | OK | — | Sin `TrustAll*`, `NoopHostnameVerifier` ni `X509TrustManager` propio |
| RED-5 | Servicios internos no expuestos | Hallazgo | Baja | En k8s la base es `ClusterIP` (`k8s/db.yml:20-25`, OK), pero la app usa el usuario creado por la imagen de Postgres, que es superusuario (`k8s/db.yml:47-51`). `docker-compose.yml` publica 3306/5432 en todas las interfaces y MySQL permite root sin contraseña (`docker-compose.yml:8`); es de desarrollo, pero conviene `127.0.0.1:3306:3306` |
| RED-6 | Cabeceras de proxy | Info | Info | Sin `server.forward-headers-strategy`. Si se publica detrás de un Ingress o balanceador, configurarlo |
| RED-7 | Pinning móvil | N/A | — | No hay app móvil |
| CLI-1 | Tokens en almacenamiento seguro | N/A | — | Web renderizada en el servidor, sin tokens en el cliente |
| CLI-2 | Sin secretos en el bundle | N/A | — | Sin JS propio con configuración; solo webjars de Bootstrap y Font Awesome |
| CLI-3 | Sin fugas locales | N/A | — | No hay cliente móvil ni sesión de usuario |
| CLI-4 | WebViews y deep links | N/A | — | No hay app móvil |
| CLI-5 | Permisos del SO | N/A | — | No hay app móvil |
| CLI-6 | Auth local | N/A | — | No hay app móvil |
| CLI-7 | Actualizaciones y plataforma mínima | N/A | — | No hay app móvil |
| DEP-1 | Lockfile y builds reproducibles | Hallazgo | Baja | Maven fija las versiones por BOM y propiedades, y está el wrapper (`.mvn/wrapper/maven-wrapper.properties`). Gradle no tiene `gradle.lockfile`. Ningún wrapper declara `distributionSha256Sum` para verificar la distribución que descarga |
| DEP-2 | Sin CVEs altos/críticos en runtime | Info | Info | No se pudo correr un SCA: no hay OWASP Dependency-Check, Trivy ni OSV-Scanner instalados y la regla prohíbe instalar global. Spring Boot 4.2.0 es reciente. Correr `./mvnw org.owasp:dependency-check-maven:check` o `trivy fs .` en CI |
| DEP-3 | Actualización automática | Hallazgo | Media | No hay `.github/dependabot.yml` ni `renovate.json` (`ls .github` → `dco.yml`, `workflows`). Faltan los ecosistemas `maven`/`gradle`, `github-actions` y `docker` |
| DEP-4 | Inventario y dependencias sin uso | OK | — | Plugin CycloneDX para SBOM (`pom.xml:287`, `build.gradle:8`) |
| DEP-5 | Origen de las dependencias | OK | — | Solo Maven Central (`build.gradle:25`); no hay dependencias por URL ni git |
| CONT-1 | No correr como root | Hallazgo | Media | `k8s/petclinic.yml:31-58` y `k8s/db.yml:43-73` no tienen `securityContext` (`runAsNonRoot`, `allowPrivilegeEscalation: false`). `.devcontainer/Dockerfile` es solo para Gitpod (usuario `vscode`), no aplica a runtime |
| CONT-2 | Imagen base mínima y fijada | Hallazgo | Media | `k8s/petclinic.yml:33`: `image: dsyer/petclinic` sin tag ni digest (equivale a `latest`) y de una cuenta personal de Docker Hub, no construida desde este repo. `postgres:19.0` y `mysql:26.10` sí tienen tag, pero no digest |
| CONT-3 | Sin secretos en la imagen | OK | — | El único Dockerfile no tiene `ENV`/`ARG` con secretos ni `COPY .` |
| CONT-4 | Escaneo de imagen | Hallazgo | Baja | Ningún workflow escanea imágenes (`grep trivy\|grype\|scout` sin resultados) |
| CONT-5 | Runtime acotado | Hallazgo | Baja | Los Deployments de `k8s/` no tienen `resources.limits`, `readOnlyRootFilesystem` ni `capabilities.drop`. Sí tienen probes |
| CI-1 | Permisos mínimos del token | Hallazgo → **Arreglado** | Media | Los 3 workflows no declaraban `permissions:` y heredaban el default del repo. Ahora tienen `permissions: contents: read` |
| CI-2 | Actions fijadas | Hallazgo | Media | Actions de terceros por tag, no por SHA: `helm/kind-action@v1.15.2` (`deploy-and-test-cluster.yml:24`), `gradle/actions/setup-gradle@v6.4.1` (`gradle-build.yml:32`). `actions/*` por versión es aceptable (Baja) |
| CI-3 | Sin código no confiable con privilegios | OK | — | No hay `pull_request_target` ni `workflow_run`, ni `${{ github.event.* }}` en `run:` |
| CI-4 | Higiene de secretos en CI | OK | — | Los workflows no usan `secrets.*` ni `set -x` |
| CI-5 | Controles automáticos | Hallazgo | Media | En los PR solo corren build y tests (`maven-build.yml`, `gradle-build.yml`). No hay escaneo de secretos (gitleaks/trufflehog), SCA ni CodeQL |
| CI-6 | Flujo de deploy controlado | N/A | Info | No hay deploy a un entorno real: `deploy-and-test-cluster.yml` levanta un cluster `kind` efímero. La protección de `main` no se ve desde el repo: verificar en Settings → Branches |

Resumen: 18 OK · 22 Hallazgos (1 crít., 1 alta, 10 medias, 8 bajas, 2 info) · 21 N/A

(Los 3 hallazgos arreglados en esta pasada, SEC-4, CI-1 y SEC-2, se cuentan como hallazgos.)

## Arreglado en esta pasada
- SEC-4: Actuator expone solo `health,info` en lugar de `*` (`src/main/resources/application.properties:18-22`). Para tener más endpoints en local: `MANAGEMENT_ENDPOINTS_WEB_EXPOSURE_INCLUDE=*`. Las probes de k8s (`/livez`, `/readyz`) dependen de `health` y siguen funcionando. Verificado con `./mvnw -B verify -Dcheckstyle.skip=true` → 81 tests, 0 fallos (4 omitidos: los de MySQL/Postgres con Testcontainers, porque no hay Docker en este entorno).
- CI-1: `permissions: contents: read` a nivel de workflow en `.github/workflows/maven-build.yml:12`, `gradle-build.yml:12` y `deploy-and-test-cluster.yml:13`. Ninguno escribe en el repo. Sin `actionlint` disponible: validado leyendo los archivos.
- SEC-2: `.gitignore` ahora ignora `.env`, `.env.*` (salvo `.env.example`), `*.pem`, `*.key`, `*.jks`, `*.p12` y `*.pfx`. Verificado con `git check-ignore`; ningún archivo versionado queda ignorado (`git ls-files -ci --exclude-standard` vacío).

## Pendiente (por prioridad)
1. [Crítica] AZ-1 — Si la app se va a publicar con datos reales, agregar `spring-boot-starter-security` con una `SecurityFilterChain` que exija autenticación (`anyRequest().authenticated()`) y abra solo `/`, `/resources/**`, `/webjars/**` y `/actuator/health/**`. Eso también resuelve AUTH-7 (CSRF por defecto), RED-2 (cabeceras por defecto) y da la base para LOG-4. No se hizo ahora porque cambia el comportamiento visible y el modelo de acceso.
2. [Media] SEC-3 — Sacar los valores por defecto de `spring.datasource.password` (y de la URL y el usuario) en `application-mysql.properties:3-5` y `application-postgres.properties:3-5`, para que la app no arranque sin las variables. No se tocó porque rompe el `docker compose` + `--spring.profiles.active=mysql` documentado en el README.
3. [Media] CONT-2 — Reemplazar `dsyer/petclinic` por una imagen construida desde este repo (`./mvnw spring-boot:build-image`) y publicada en un registry propio, fijada por digest.
4. [Media] CONT-1 / CONT-5 — `securityContext` con `runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true` (con `emptyDir` en `/tmp`), `capabilities.drop: [ALL]` y `resources.limits` en `k8s/petclinic.yml`. Hay que probarlo en el cluster, por eso no se cambió.
5. [Media] RED-1 / RED-2 — Exponer la app por un Ingress con TLS en lugar de `NodePort` y agregar cabeceras de seguridad (las de Spring Security por defecto alcanzan).
6. [Media] DEP-3 — Crear `.github/dependabot.yml` con los ecosistemas `maven`, `gradle`, `github-actions` y `docker`. Abre PRs automáticos, así que lo decide el equipo.
7. [Media] CI-2 — Fijar `helm/kind-action` y `gradle/actions/setup-gradle` por SHA completo (con el tag en un comentario).
8. [Media] CI-5 — Sumar escaneo de secretos (gitleaks), SCA (Dependency-Check u OSV-Scanner) y CodeQL a los workflows de PR.
9. [Media] AUTH-7 — CSRF: viene resuelto con el punto 1.
10. [Baja] RED-5 — Que la app use un usuario de base sin privilegios de superusuario; en `docker-compose.yml`, publicar los puertos solo en `127.0.0.1` y quitar `MYSQL_ALLOW_EMPTY_PASSWORD`.
11. [Baja] SEC-1 — Mover el Secret de `k8s/db.yml` a un gestor (Sealed Secrets o External Secrets) si el manifiesto se usa fuera de la demo. Si esa contraseña se reutilizó en algún entorno real, rotarla.
12. [Baja] AZ-4 — Usar `setAllowedFields` explícitos (whitelist) en lugar de `setDisallowedFields` en los `@InitBinder`, o DTOs de formulario.
13. [Baja] DEP-1 — Agregar `distributionSha256Sum` a los dos wrappers y activar el dependency locking de Gradle.
14. [Baja] CONT-4 — Escanear la imagen (Trivy) en CI cuando exista un build de imagen propio.
15. [Baja] LOG-1 / LOG-4 — Quitar o restringir `/oups` en el perfil de producción y registrar eventos de seguridad al agregar autenticación.

## Límites de esta auditoría
- DEP-2: no se corrió un análisis de CVEs de dependencias porque no hay herramienta SCA instalada y no se instalan herramientas globales.
- Sin Docker en el entorno: no se corrieron los tests de integración de MySQL/Postgres (Testcontainers) ni se construyeron imágenes.
- RED-1, RED-2 y RED-6 dependen del entorno desplegado (TLS real, cabeceras del balanceador); no se consultó ningún entorno.
- La protección de rama, las reviews obligatorias y la configuración de Actions a nivel de organización no se ven desde el repo.
- El checkstyle `nohttp` (`./mvnw verify`) falla por un archivo de la carpeta no versionada `.claude/` (`references/stacks/expo-react-native.md`, una URL de ejemplo sin TLS). No es del proyecto, pero rompe el build local mientras esa carpeta esté en el árbol. La verificación se hizo con `-Dcheckstyle.skip=true`.
