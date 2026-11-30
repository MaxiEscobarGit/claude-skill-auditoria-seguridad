# 06 · Red y TLS

### RED-1 · HTTPS en todo lo que sale a internet
- **Revisar:** el tráfico externo va solo por TLS 1.2+ con certificado público (lo termine la app, un reverse proxy
  o el load balancer); HTTP redirige o no se sirve; las apps cliente no permiten cleartext en release.
- **Por qué:** sin TLS, credenciales y tokens viajan legibles.
- **Cómo se ve:** URLs `http://` de la API en el build de producción, `usesCleartextTraffic="true"`, `NSAllowsArbitraryLoads`.
- **OWASP:** ASVS 12.1.1, 12.2.1, 12.2.2 · MASVS-NETWORK-1

### RED-2 · Cabeceras de seguridad
- **Revisar:** `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Content-Security-Policy` con
  `frame-ancestors` (o `X-Frame-Options`) en lo que renderiza HTML, `Referrer-Policy`. Que el `Content-Type` sea el correcto.
- **Por qué:** son defensas baratas contra downgrade, clickjacking, sniffing y XSS.
- **Cómo se ve:** sin Helmet/middleware de cabeceras, reverse proxy sin `header` de seguridad.
- **OWASP:** ASVS 3.4.1, 3.4.3, 3.4.4, 3.4.5, 3.4.6, 4.1.1

### RED-3 · CORS cerrado
- **Revisar:** `Access-Control-Allow-Origin` con una lista fija de orígenes por entorno; nunca `*` junto con
  credenciales ni reflejar el `Origin` que llega; métodos y headers acotados.
- **Por qué:** un CORS que refleja cualquier origen permite que otro sitio lea respuestas autenticadas.
- **Cómo se ve:** `cors({ origin: true, credentials: true })`, `allowedOriginPatterns("*")`, `CORS_ALLOW_ALL_ORIGINS = True`.
- **OWASP:** ASVS 3.4.2 · API8:2023

### RED-4 · Los clientes salientes validan certificados
- **Revisar:** ningún cliente HTTP desactiva la verificación TLS (ni en "solo para dev" que llega a prod).
- **Por qué:** sin verificación, cualquiera en el camino hace man-in-the-middle.
- **Cómo se ve:** `verify=False`, `rejectUnauthorized: false`, `NODE_TLS_REJECT_UNAUTHORIZED=0`, `TrustAllCerts`, `InsecureSkipVerify: true`.
- **OWASP:** ASVS 12.3.2 · MASVS-NETWORK-1

### RED-5 · Servicios internos no expuestos
- **Revisar:** base de datos, cache, colas y paneles internos no publican puertos a internet; se conectan con
  credenciales propias de mínimo privilegio y, si cruzan una red no confiable, con TLS.
- **Por qué:** un Postgres o Redis expuesto es de los hallazgos más comunes en servidores escaneados.
- **Cómo se ve:** `ports: ["5432:5432"]` en el compose de producción, Redis sin contraseña, el usuario de la app es superusuario de la base.
- **OWASP:** ASVS 12.3.1, 12.3.3, 13.2.1, 13.2.2 · API8:2023

### RED-6 · Cabeceras de proxy confiables
- **Revisar:** si hay reverse proxy, la app confía en `X-Forwarded-*` solo desde ese proxy (para IP real, esquema y
  host), y el rate limit usa esa IP real.
- **Por qué:** si cualquiera puede mandar `X-Forwarded-For`, el rate limit por IP se esquiva cambiando el header.
- **Cómo se ve:** `app.set('trust proxy', true)` sin acotar, leer `X-Forwarded-For` a mano sin proxy de por medio.
- **OWASP:** ASVS 4.1.3, 15.3.4

### RED-7 · Pinning en apps móviles (según riesgo)
- **Revisar:** apps que manejan datos sensibles (finanzas, salud) evalúan pinning del certificado o la clave pública
  de su propio backend, con plan de rotación. Para el resto, Hallazgo Info o N/A con el motivo.
- **Por qué:** protege contra CAs comprometidas o instaladas por el usuario o un MDM.
- **Cómo se ve:** app bancaria sin pinning; pinning con un solo pin y sin backup (riesgo de dejar la app sin red).
- **OWASP:** MASVS-NETWORK-2 · N/A si no hay app móvil
