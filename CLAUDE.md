# Lead Master · pagina-leadm (página web)

Notas para Claude en este repo.

Trabajo de este repo: es de la página de Lead Master, o sea Interna (`cliente` vacío).

## Registrar el trabajo en «Mi operación» (siempre)

Sergio y Kevin hacen muchos arreglos con Claude que nunca pasan por el tablero de
/super → Mi operación. Por eso, **cada vez que termines un trabajo** (un fix, una
función nueva, un cambio de datos o de configuración que quedó hecho), regístralo en
el tablero antes de tu último mensaje. No preguntes si registrarlo: hazlo y dilo en
una línea al final («Registrado en Mi operación: tarea #81, hecha»).

La API está en el backend (tracker_v1). En las sesiones en la nube el proxy pone el
`x-cron-secret`; no hace falta ninguna clave. Fuera de la nube, agrega
`-H "x-cron-secret: $CRON_SECRET"` si tienes esa variable.

1. **Primero revisa el tablero** para no duplicar:
   ```bash
   curl -sS "https://tracker-v1-mhx6.onrender.com/cron/operacion/tareas?dias=30"
   ```
   Devuelve `tareas` (abiertas + hechas en los últimos 30 días), `clientes` (`id`, `nombre`)
   y `responsables`.
2. **Si ya hay una tarea de eso** (abierta o hecha, aunque el título no sea igual):
   - si ya estaba hecha y no agregaste nada nuevo → no hagas nada (no se crea de nuevo);
   - si no → mándala con su `idTarea`: se cierra, se le suma lo que se hizo y no se crea otra.
3. **Si no existe**, crea **una sola** tarea:
   - de un cliente → `cliente` = su `id` de la lista;
   - general, o de varios clientes → sin `cliente` (queda «Interna») y en la descripción
     di a qué clientes tocó;
   - varios arreglos en la misma sesión → una tarea con un punto de `hecho` por arreglo.
     Si ya la creaste antes en esta sesión, vuelve a mandar con su `idTarea`.
   ```bash
   curl -sS -X POST https://tracker-v1-mhx6.onrender.com/cron/operacion/registrar \
     -H 'Content-Type: application/json' -d @- <<'JSON'
   {
     "titulo": "Reporte de acciones manuales con filtro por asesor",
     "descripcion": "Qué se hizo y para qué, en 2-4 líneas, en palabras del equipo (sin jerga).",
     "hecho": ["Filtro por asesor en el reporte", "Corregido el total del mes"],
     "cliente": 12,
     "responsable": "Sergio",
     "tipo": "desarrollo",
     "inicio": "2026-12-07T14:05:00Z"
   }
   JSON
   ```

Campos:
- `responsable`: quien trabajó contigo, «Sergio» o «Kevin». Si no lo sabes, pregúntalo una vez.
- `tipo`: `desarrollo` (código o función nueva) o `soporte` (revisar o arreglar un caso,
  datos, configuración).
- `inicio`: cuándo empezó el trabajo (en la nube, el `created_at` de `get_session`; si no,
  la hora del primer mensaje). Con eso se mide cuánto se demoró.
- `estado`: `hecha` por defecto. Usa `en_curso` solo si el trabajo quedó a medias, y dilo.
- `idTarea`: para cerrar o completar una tarea que ya existe.
- `seco: true`: dice qué haría sin escribir nada.

Al grupo de WhatsApp del tablero no sale un mensaje por cada tarea: lo hecho llega en el
resumen del día (6 p. m. de Bogotá). Si la llamada falla (401, sin red…), dile al usuario
que no quedó registrada y por qué; no la registres por otra vía.

No registres preguntas o explicaciones sin cambios, ni lo que el usuario pida no registrar.
