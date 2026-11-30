Armé una skill de Claude Code para auditar la seguridad de cualquier proyecto, y la liberé como open source. 🔐

Le pedís "revisá la seguridad" y detecta el stack, recorre 10 bloques y 61 puntos, y te devuelve un informe con OK / Hallazgo / N/A, severidad y evidencia (archivo:línea).
Cubre secretos, auth y sesiones, IDOR/BOLA, entradas, logs, CORS/TLS, almacenamiento móvil, dependencias, contenedores y CI/CD.
Cada punto está mapeado a OWASP ASVS 5.0, MASVS 2.1 y API Security Top 10 2023, con los IDs verificados contra las fuentes oficiales.
Trae packs para Spring Boot, Node, Python, Expo/React Native y Docker + GitHub Actions; si tu stack no tiene pack, igual aplica el núcleo con búsquedas genéricas.
Arregla en la misma pasada solo lo chico y seguro, lo grande lo deja priorizado, y nunca imprime un secreto.
Sumar un stack nuevo es completar una plantilla. En el repo hay dos informes de corridas reales contra proyectos públicos.

👉 github.com/MaxiEscobarGit/claude-skill-auditoria-seguridad

#ClaudeCode #AppSec #OWASP #DevSecOps #CiberSeguridad #OpenSource
