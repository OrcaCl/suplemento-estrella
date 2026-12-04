---
description: Guarda en brain/ y SPEC.md todo lo pendiente desde el último ward o cierre de sesión, y hace commit local (sin push). No usar para commits de código intermedios; para cerrar sesión usar keepit.
---

## Instrucciones

Al recibir la palabra "ward" del humano, ejecutar en orden:

0. **Aviso de colisión — verificación silenciosa, antes de escribir nada.** Buscar (sin anunciarlo) en el proyecto comandos o skills locales que respondan a los mismos nombres: `.claude/commands/{ward,keepit}.md` y `.claude/skills/{ward,keepit}/`. **Si no existe ninguno, no decir nada: no anunciar la búsqueda ni preguntar si hay colisiones.** Si existe alguno, avisar al humano qué archivo es, mostrar en qué se diferencia de este comando (qué pasos hace y cuáles no) y **no sobrescribirlo ni borrarlo sin confirmación**. Un comando local heredado de versiones anteriores suele seguir el modelo antiguo que acumula en `SPEC.md` — ver `skills/spec-driven-development/references/migracion-0.12.md`.
0a. **Oferta de la convención de comentarios — una sola vez.** Si el `CLAUDE.md` del proyecto no menciona `code-comment-convention` ni tiene la sección `## Comentarios en el código`, avisar al humano que existe la skill `code-comment-convention` (el código explica QUÉ y CÓMO, los comentarios el POR QUÉ; una limpieza no elimina comentarios de decisión, regla de negocio, workaround o seguridad) y **ofrecer** agregar la sección a `CLAUDE.md`. Si acepta, agregarla (texto en `skills/code-comment-convention/references/migracion-0.13.md`). Si rechaza, dejar en `CLAUDE.md` la línea `Comentarios en el código: convención no adoptada (decisión del humano, AAAA-MM-DD)` para no volver a ofrecerla. No modificar `CLAUDE.md` sin su respuesta.
1. Revisar qué se hizo desde el último ward o cierre de sesión: commits de código sin documentar, cambios relevantes, decisiones tomadas en la conversación.
2. **`brain/sesiones.md`** — agregar entrada con hitos, archivos clave y resultados medibles.
3. **`SPEC.md`** — reemplazar, no acumular (ver skill `spec-driven-development`, secciones "Árbitro de destino", "Reemplazar, no acumular" y "Regla de cierre de un ítem"):
   - **Cerrar un ítem:** borrar su fila de la §3 → insertarla en `spec/cerrados.md` **con el mismo ID que traía en la lista de pendientes**, en su posición por ID ascendente (el archivo se ordena por ID, no por orden de llegada), con formato `**ID — ✅ CERRADO (fecha)[, motivo].** Título. 1–2 frases de qué se hizo o por qué se descartó + evidencia` → agregar el ID a la lista "Cerrados" de la §3. Si el ítem se cierra por "ya estaba hecho", la evidencia debe ser **verificable** (consulta, test o commit), no solo "se implementó".
   - La fila "Última sesión" de la §2 se sobrescribe (≤ ~400 caracteres). Filas "Sesión anterior": exactamente las que declare `sesiones_anteriores_en_spec` (por defecto 0); lo más antiguo vive solo en `brain/sesiones.md`.
   - "Última actualización" es solo la fecha; el footer es una línea (≤ ~300 caracteres) con versión, fecha y métricas clave del dominio.
   - La narrativa va a `brain/sesiones.md`, nunca a `SPEC.md`.
4. **Reconciliación de pendientes.** Buscar `- [ ]` y listas de pendientes **fuera de §3** (secciones "Próxima sesión", "Prioridad N", "Pendientes de X", checklists dentro de otras secciones): consolidar cada uno como ítem de §3 o marcarlo obsoleto/cerrado con fecha. Revisar también si la narrativa de esta sesión dejó colas sin ítem (algo "quedó pendiente" solo en prosa) y proponerlas como ítems nuevos — con ID nuevo, nunca reutilizando uno cerrado.
5. **`brain/index.md`** — actualizar si hay registros nuevos de cualquier categoría (solo tabla + puntero a `sesiones.md`, nunca resumen de sesión — ver skill `brain-kms`).
6. **Crear el registro que corresponda, según la categoría** (ver skill `brain-kms` para el criterio completo de cuál usar):
   - **`brain/reports/ADR-NNN.md`** — decisión que afecta lo que el sistema hace o cómo se comporta
   - **`brain/reports/INT-NNN.md`** — decisión que afecta solo cómo el humano y Code trabajan juntos (proceso, herramientas, o convenciones de comunicación)
   - **`brain/reports/NOC-NNN.md`** — hallazgo de riesgo o cuidado mixto, a monitorear, sin ser todavía una decisión
   - **`brain/reports/DEP-NNN.md`** — retiro de una herramienta, archivo, patrón o plugin
   - **`brain/reports/REF-NNN.md`** — hallazgo u observación propia de este proyecto
   - **`brain/reports/REFX-NNN.md`** — referencia traída manualmente desde otro proyecto (nunca consultada por Code por su cuenta — ver guardrail abajo)
7. Mostrar al humano un resumen breve de lo que se va a registrar **antes** de escribir los archivos — no asumir silenciosamente qué contó como hito, ni qué categoría corresponde si hay ambigüedad entre dos.
8. Completar la sección `## Commit` de cualquier `ADR`/`INT`/`NOC`/`DEP` creado en esta sesión, apuntando a la entrada de `sesiones.md` recién agregada.
9. **Chequeo de `SPEC.md` — antes del commit:** revisar la lista de consistencia de la skill `spec-driven-development` ("Tamaño de `SPEC.md`"): filas "Sesión anterior" = `sesiones_anteriores_en_spec`, footer de una línea con la misma versión que la cabecera, ningún `- [ ]` fuera de §3 ni `[x]` dentro de ella, IDs sin duplicar. Corregir lo que falle antes de commitear. El tamaño es solo un aviso: si el archivo pasa de `spec_tope_lineas` (1000 por defecto) o está al 80 %, informar al humano y proponer condensar, pero **no frenar el commit**.
10. **Antes del commit:** `git status --short`; agregar al índice **solo por ruta** los archivos del registro (`brain/`, `SPEC.md`, `spec/` y lo que el registro tocó), nunca `git add -A` ni `git add .`; si hay cambios sin relación o archivos con aspecto de secreto (`.env`, claves, `*.pem`), no incluirlos y avisar. Luego `git commit` con mensaje descriptivo del período cubierto. **Sin `git push`:** ward guarda localmente; el push lo hace `keepit` al cerrar la sesión. Informar al humano que quedó commit local sin pushear.

No usar este comando para commits de código intermedios — es exclusivamente para el registro de documentación (`brain/`, `SPEC.md`) según la skill `documentation-convention`. Code puede ejecutar este mismo procedimiento por su cuenta al terminar una tarea que cruce el umbral de conocimiento nuevo (`registro: umbral`, ADR-012); en ese caso el paso 7 se cumple informando el resumen justo después del commit, y sigue sin haber `git push`.

## Guardrail — REFX nunca dispara navegación a otro proyecto

Si el paso 6 involucra crear o referenciar un `REFX-NNN.md`, ese contenido es información que el humano trae manualmente — **Code no navega, lee, ni consulta el proyecto de origen mencionado**, ni siquiera "para tener más contexto" antes de escribir el registro. Si hace falta más información del otro proyecto, eso se pide explícitamente al humano; nunca es una decisión autónoma de ir a buscarla.

## Uso

Se invoca diciendo "ward" en la conversación (o `/suplemento-core:ward`). Sin argumentos — siempre opera sobre todo lo pendiente de registrar desde el último ward o cierre de sesión.
