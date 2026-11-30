# Pack: <Stack> (<lenguajes / frameworks>)

<!-- Copiá este archivo como references/stacks/<stack>.md, completalo y sumá una fila a la tabla
     "Detectar el stack" de SKILL.md. No repitas el "por qué" del núcleo: acá van solo archivos,
     comandos y qué mirar. Los IDs son los de references/checklist/. -->

**Se activa con:** <archivos y dependencias que lo identifican, ej. `go.mod`>
**Herramientas:** <audit/linters que usa el pack y qué hacer si no están instalados>

## Archivos clave
- Configuración por entorno: <rutas típicas>
- Seguridad / auth: <rutas o nombres típicos>
- Dependencias: <manifiesto y lockfile>

## Comandos por punto

Agrupá por bloque. Cada línea lleva el ID en un comentario. Los comandos corren desde la raíz del
subproyecto y nunca imprimen valores de secretos (cortá con `| cut -d: -f1,2`). Los puntos que no
tengan nada propio del stack no se listan: se usan las búsquedas de `_generico.md`.

```bash
# SEC-3 <qué busca>
<comando>
# AZ-1 <qué busca>
<comando>
```

Qué mirar (lo que el grep no resuelve solo):
- **AUTH-5:** <dónde se valida el token en este framework y qué opción hay que chequear>

## Arreglos chicos típicos
- <ID>: <cambio de una o pocas líneas que suele cerrar el hallazgo en este stack>

## Falsos positivos frecuentes
- <coincidencias que dan los greps y no son problema>
