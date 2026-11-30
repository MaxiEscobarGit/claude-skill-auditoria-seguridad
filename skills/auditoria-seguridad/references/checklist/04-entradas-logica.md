# 04 · Validación de entradas y lógica de negocio

### IN-1 · Validación en el servidor
- **Revisar:** todo dato que entra (body, query, path, headers, archivos, mensajes de colas) se valida en el backend
  por tipo, formato, rango y largo, con un esquema o anotaciones, y el validador está efectivamente activado.
- **Por qué:** la validación del cliente es UX; la del servidor es la que vale.
- **Cómo se ve:** controllers sin `@Valid`/esquema; `req.body.x` usado directo; strings sin largo máximo.
- **OWASP:** ASVS 2.2.1, 2.2.2 · MASVS-CODE-4

### IN-2 · Consultas y comandos parametrizados
- **Revisar:** SQL/NoSQL/ORM con parámetros, nunca concatenando input; nada de shell con input del usuario
  (o con lista de argumentos y sin shell).
- **Por qué:** inyección sigue siendo la forma más directa de leer o borrar la base entera.
- **Cómo se ve:** `"SELECT … WHERE name = '" + name + "'"`, f-strings en `execute()`, `$where`/`$regex` de Mongo con input,
  `exec("convert " + file)`, `subprocess(..., shell=True)`.
- **OWASP:** ASVS 1.2.4, 1.2.5

### IN-3 · Sin ejecución dinámica ni deserialización insegura
- **Revisar:** sin `eval`/`Function`/`exec`, sin SpEL/OGNL/templates armados con input, sin deserializar objetos
  arbitrarios (`pickle`, `ObjectInputStream`, `yaml.load` inseguro), parsers XML sin entidades externas.
- **Por qué:** cada uno de esos es ejecución remota de código.
- **Cómo se ve:** `pickle.loads(request.data)`, `render_template_string(user_input)`, `new ObjectInputStream(req.getInputStream())`.
- **OWASP:** ASVS 1.3.2, 1.3.7, 1.5.1, 1.5.2

### IN-4 · Límites de recursos
- **Revisar:** tamaño máximo de body y de archivos, paginación con tope (`limit ≤ N`), rangos de fecha acotados,
  timeouts en llamadas salientes, rate limit en operaciones caras (búsquedas, exports, llamadas a LLMs, envío de emails/SMS).
- **Por qué:** una sola request sin tope puede tirar el servicio o generar una factura.
- **Cómo se ve:** `?limit=1000000` aceptado; uploads sin tamaño máximo; un endpoint que llama a un LLM sin cuota por usuario.
- **OWASP:** ASVS 2.4.1, 5.2.1, 15.2.2 · API4:2023, API6:2023

### IN-5 · SSRF y consumo de APIs de terceros
- **Revisar:** si el backend pide URLs que vienen del usuario, hay allowlist de destinos y se bloquean IPs internas
  y metadata del cloud; las respuestas de terceros se validan como input no confiable; los clientes HTTP no siguen
  redirects sin control y tienen timeout.
- **Por qué:** SSRF convierte al servidor en un proxy hacia la red interna; una API de terceros comprometida es input malicioso.
- **Cómo se ve:** `fetch(req.query.url)`, webhooks configurables sin validar destino, JSON externo deserializado sin esquema.
- **OWASP:** ASVS 1.3.6, 13.2.4, 15.3.2 · API7:2023, API10:2023

### IN-6 · Lógica de negocio consistente
- **Revisar:** operaciones de varios pasos son atómicas (transacción), los flujos respetan la secuencia esperada,
  hay locking donde hay cupos o saldos, montos en tipos exactos (enteros en centavos o decimal) y sin negativos
  ni ceros donde no corresponde.
- **Por qué:** los bugs de lógica no los encuentra un scanner y suelen ser los que cuestan plata.
- **Cómo se ve:** `double` para dinero; dos requests simultáneas que gastan el mismo saldo; pasos de checkout salteables.
- **OWASP:** ASVS 2.2.3, 2.3.1, 2.3.3, 2.3.4 · API6:2023

### IN-7 · XSS en frontends web
- **Revisar:** el framework escapa por defecto y no se lo esquiva con datos del usuario (`dangerouslySetInnerHTML`,
  `v-html`, `innerHTML`, `|safe`, `th:utext`); HTML enriquecido pasa por un sanitizador conocido; hay CSP (ver RED-2).
- **Por qué:** un XSS ejecuta código con la sesión de la víctima.
- **Cómo se ve:** `el.innerHTML = comment.text`, `{{ body|safe }}` con contenido de usuarios.
- **OWASP:** ASVS 1.2.1, 1.3.1, 3.2.2 · N/A si no hay frontend web

### IN-8 · Archivos subidos
- **Revisar:** tipo y tamaño validados en el servidor, nombre generado por la app (no el del usuario), guardados
  fuera del web root o en un bucket privado, sin ejecución.
- **Por qué:** un upload sin control es path traversal, almacenamiento infinito o una webshell.
- **Cómo se ve:** `path.join(UPLOAD_DIR, file.originalname)`, extensión validada solo en el cliente.
- **OWASP:** ASVS 5.2.1, 5.2.2, 5.3.1, 5.3.2 · N/A si no hay uploads
