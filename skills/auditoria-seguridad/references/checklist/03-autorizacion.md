# 03 · Autorización y aislamiento entre usuarios

### AZ-1 · Denegar por defecto
- **Revisar:** la configuración global exige autenticación para todo y abre solo una allowlist explícita
  (login, registro, health, docs si corresponde). Un endpoint nuevo nace protegido.
- **Por qué:** si la protección es opt-in por endpoint, el próximo endpoint que alguien olvide queda público.
- **Cómo se ve:** `anyRequest().permitAll()`, middleware de auth aplicado ruta por ruta, `AllowAny` como default en DRF.
- **OWASP:** ASVS 8.2.1, 8.3.1 · API5:2023

### AZ-2 · Cada objeto se filtra por dueño (IDOR/BOLA)
- **Revisar:** toda lectura, edición o borrado por ID incluye al usuario o tenant autenticado en la consulta
  (`WHERE id = ? AND user_id = ?`), y el usuario sale del token o la sesión, nunca del body, query o path.
  Si el recurso existe pero es de otro, la respuesta es 404 (o 403) sin filtrar datos.
- **Por qué:** es la vulnerabilidad #1 de APIs: cambiar `/orders/41` por `/orders/42` y ver lo de otro.
- **Cómo se ve:** `findById(id)` sin chequear dueño; `userId` recibido como parámetro; joins que cruzan tenants.
- **OWASP:** ASVS 8.2.2, 8.4.1, 10.3.3 · API1:2023

### AZ-3 · Funciones privilegiadas verificadas en el servidor
- **Revisar:** endpoints de admin, soporte o internos chequean rol/permiso en el backend; el frontend que esconde
  botones no cuenta. Operaciones masivas o de export tienen su propio permiso.
- **Por qué:** cualquiera puede llamar la API directo, sin pasar por la UI.
- **Cómo se ve:** `/admin/*` solo protegido por estar "oculto"; un flag `isAdmin` que manda el cliente.
- **OWASP:** ASVS 8.2.1, 8.3.1, 8.4.2 · API5:2023

### AZ-4 · Control a nivel de propiedad (mass assignment y sobreexposición)
- **Revisar:** la entrada se mapea a DTOs/esquemas con campos explícitos (no se bindea la entidad entera) y la
  salida devuelve solo lo necesario (nunca hashes, tokens, flags internos ni datos de otros).
- **Por qué:** permite ascender privilegios mandando `"role": "admin"` o leer campos que la UI no muestra.
- **Cómo se ve:** `Model.update(req.body)`, `@RequestBody User user`, serializar la entidad JPA/ORM completa, `fields = "__all__"`.
- **OWASP:** ASVS 8.2.3, 15.3.1, 15.3.3 · API3:2023

### AZ-5 · Tests de aislamiento entre usuarios
- **Revisar:** existe al menos un test que crea dos usuarios y verifica que A no puede leer, editar ni borrar recursos
  de B en cada tipo de recurso. Endpoints nuevos se suman al test.
- **Por qué:** AZ-2 se rompe en silencio con un refactor; el test es lo que lo detecta.
- **Cómo se ve:** tests de integración solo con un usuario; ningún test espera 403/404 para un recurso ajeno.
- **OWASP:** ASVS 8.2.2 · API1:2023
