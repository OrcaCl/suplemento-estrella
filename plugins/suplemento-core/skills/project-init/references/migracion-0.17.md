# Migración a 0.17.0

La 0.17.0 cambia **cuándo** se segurizan los proyectos: la 0.16.0 aplicaba el `deny` completo y ASVS alto desde el primer día, y eso estorbaba en el desarrollo (ADR-024). Ahora hay dos modos: `desarrollo` (por defecto) y `produccion`, que aplica la skill nueva `preparar-deploy` cuando vas a desplegar.

Actualizar el plugin **no modifica tus proyectos**: cada uno se lleva al modo que le toca, de a uno y sin recrear nada.

## ¿En qué modo está cada proyecto?

| Situación | Modo que le toca |
|---|---|
| Está en desarrollo y solo tú entras y pruebas | `desarrollo` |
| Ya está desplegado o expuesto a internet | `produccion` |
| Aún no se decide | `desarrollo`; cuando despliegues, usa `preparar-deploy` |

## Llevar un proyecto a `desarrollo`

1. En `CLAUDE.md`, sección `## Seguridad`, agrega `modo_seguridad: desarrollo`. Deja `asvs_nivel` como esté si ya lo habías declarado: se aplica al desplegar.
2. En `.claude/settings.json` deja solo lo de la variante de desarrollo (`references/ignore-files-templates.md`):
   - `deny` de `*.pem`, `*.key` e `id_rsa*`.
   - Mantén `Read(./.env)` y `Read(./.env.*)` **solo si el `.env` apunta a servidores o bases reales**. Si es todo local, quítalos.
   - Elimina `Read(./brain/files/secure/**)` y cualquier `ask` sobre `secure/`: esa carpeta existe para que el agente la lea.
   - Agrega el `allow` básico (lectura, `git status/diff/log`, el comando de tests de tu stack). **Fusiona**, no sobrescribas.
3. **No relajes el `.gitignore`.** Sigue siendo completo; lo que cambia es qué puede leer el agente, no qué se versiona.
4. Si el `CLAUDE.md` tiene reglas de trabajo que frenan al agente en desarrollo (por ejemplo "no leer `.env`" con un `.env` local), revísalas: esas reglas son del proyecto, no del plugin.
5. Prueba: pídele al agente leer un archivo de `brain/files/secure/` y correr los tests; deben funcionar sin avisos de permisos.

## Llevar un proyecto a `produccion`

Corre la skill `preparar-deploy`: genera el `deny` completo, sube `asvs_nivel`, revisa el `.gitignore` y busca secretos. Pide confirmación antes de escribir.

## Cambios adicionales de la 0.17.0

| Cambio | Qué hacer |
|---|---|
| **`project-init` hace una entrevista de alcance** (problema, stack, datos y exposición, destino del `.env`, nombre del backlog) y no deja placeholders `{{…}}` sin resolver | Nada en proyectos existentes; aplica a los nuevos |
| **El aviso de colisión de `ward`/`keepit`/`housekeeping` es silencioso**: solo habla si encuentra un comando local homónimo, y no se ejecuta durante `project-init` | Nada |
| **Skill nueva `preparar-deploy`** | Úsala al desplegar |

## Referencias

- `brain/reports/ADR-024` — modo de seguridad según la etapa; reemplaza parcialmente a ADR-018 y matiza ADR-014.
- `ignore-files-templates.md` — plantillas de `.gitignore` y de `.claude/settings.json` en ambos modos.
