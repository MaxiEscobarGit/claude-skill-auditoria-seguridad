# 09 · Contenedores

ASVS no tiene un capítulo de contenedores; además del ASVS se cita el OWASP Docker Security Top 10 (D01–D10).
Todo el bloque es N/A si no hay Dockerfiles ni compose.

### CONT-1 · No correr como root
- **Revisar:** la imagen final define `USER` con un usuario sin privilegios (o la imagen base ya lo hace) y el
  compose/orquestador no lo pisa con `user: root` ni `privileged: true`.
- **Por qué:** si el proceso se compromete, root en el contenedor facilita escapar al host.
- **Cómo se ve:** Dockerfile sin `USER`; `privileged: true`; montar `/var/run/docker.sock`.
- **OWASP:** Docker D01, D04 · API8:2023

### CONT-2 · Imagen base mínima, fijada y multi-stage
- **Revisar:** base oficial y chica (slim, alpine, distroless) con tag concreto o digest, no `latest`; build en
  multi-stage para que compiladores y código fuente no lleguen a la imagen final.
- **Por qué:** menos paquetes es menos CVEs; un tag flotante cambia la imagen sin que nadie se entere.
- **Cómo se ve:** `FROM node:latest`, `FROM ubuntu` con `apt-get install build-essential` en la imagen que corre.
- **OWASP:** Docker D02, D08 · ASVS 15.2.3

### CONT-3 · Sin secretos en la imagen
- **Revisar:** no hay secretos en `ENV`/`ARG`/`COPY` (se pasan en runtime); `.dockerignore` excluye `.env`, `.git`,
  llaves; los secretos de build usan `--mount=type=secret`.
- **Por qué:** cualquiera con la imagen lee sus capas (`docker history`, extraer el tar).
- **Cómo se ve:** `ENV DB_PASSWORD=…`, `ARG NPM_TOKEN` usado en un `RUN` que queda en una capa, `COPY . .` sin `.dockerignore`.
- **OWASP:** Docker D06 · ASVS 13.3.1, 13.4.1

### CONT-4 · Escaneo de imagen
- **Revisar:** la imagen se escanea (Trivy, Grype, Docker Scout) en CI, falla con críticas/altas corregibles, y se
  reconstruye periódicamente para tomar parches de la base.
- **Por qué:** la base trae CVEs nuevos aunque el código no cambie.
- **Cómo se ve:** ningún paso de escaneo; imagen construida hace meses que nunca se volvió a construir.
- **OWASP:** Docker D02 · ASVS 15.2.1

### CONT-5 · Runtime acotado
- **Revisar:** en compose/orquestador de producción: solo se publican los puertos necesarios (el resto en red
  interna), límites de memoria/CPU, `restart` definido, healthcheck; cuando se puede, `read_only`,
  `cap_drop: [ALL]`, `security_opt: [no-new-privileges:true]`.
- **Por qué:** limita el radio de daño y evita que un servicio interno quede expuesto.
- **Cómo se ve:** todos los servicios con `ports:`; sin límites de memoria; `network_mode: host`.
- **OWASP:** Docker D03, D04, D07 · API4:2023, API8:2023
