# Plantillas — .gitignore y reglas `deny` de Claude Code

Dos mecanismos con propósitos distintos, generados juntos:

- **`.gitignore`** responde: "¿esto se versiona?"
- **`.claude/settings.json` → `permissions.deny`** responde: "¿puede el agente leer esto?"

> **`.claudeignore` no funciona.** La documentación oficial de permisos de Claude Code dice: *"If your project has a `.claudeignore` file, it has no effect, so move its entries into `Read` deny rules."* Hasta la versión 0.15 este plugin generaba un `.claudeignore` y lo presentaba como protección de secretos: era una protección que no existía. Si un proyecto tiene uno, trasladar sus entradas a reglas `deny` y eliminarlo.

---

## .gitignore

```gitignore
# Entorno / dependencias (ajustar según el lenguaje del proyecto — ver skill tooling-roles)
__pycache__/
*.py[cod]
*.pyo
.venv/
venv/
env/
node_modules/

# Variables de entorno y secretos
.env
.env.*
*.env
!.env.example
*.pem
*.key
id_rsa*
credentials*.json
secrets/

# Base de datos local
*.db
*.sqlite3

# Archivos subidos y datos de instancia
instance/

# Logs
*.log
logs/

# Editor
.vscode/

# Claude Code
.claude/cache/
.claude/settings.local.json

# Build artifacts
*.egg-info/
dist/
build/

# Test artifacts
.coverage
.pytest_cache/

# OS
.DS_Store
Thumbs.db

# Brain — contenido privado (solo si el proyecto usa la estructura completa).
# La carpeta se conserva con un .gitkeep vacío; su contenido nunca se versiona.
brain/files/secure/*
!brain/files/secure/.gitkeep
```

**Por qué la excepción `!brain/files/secure/.gitkeep`:** sin ella, `secure/` no existe en un clon nuevo y hay que crearla a mano, y la estructura documentada apunta a una carpeta ausente. El `.gitkeep` está vacío, así que no contradice "el contenido nunca se versiona". Crear el archivo vacío al inicializar el proyecto (Paso 1 de `project-init`).

`.claude/settings.local.json` se ignora aunque Claude Code lo agregue a la exclusión global de git al escribirlo: si el archivo se crea a mano, nadie más lo ignora por ti.

---

## .claude/settings.json — según el modo de seguridad (ADR-024)

Archivo compartido del proyecto (se versiona). Hay dos variantes; `project-init` genera la de **desarrollo** y la skill `preparar-deploy` pasa a la de **producción**. El modo se declara en `CLAUDE.md` (`modo_seguridad`).

### Modo desarrollo (por defecto)

Solo el humano entra y prueba; no hay agentes autónomos ni scripts que corran solos. Se protegen las llaves, se permite lo cotidiano y `brain/files/secure/` queda **legible** (su propósito es darle contexto al modelo; lo protege el `.gitignore`).

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "allow": [
      "Read(./**)",
      "Bash(git status)",
      "Bash(git diff *)",
      "Bash(git log *)",
      "Bash({{comando de tests del stack, por ejemplo: pytest *}})"
    ],
    "deny": [
      "Read(**/*.pem)",
      "Read(**/*.key)",
      "Read(**/id_rsa*)"
    ]
  }
}
```

**Si el `.env` apunta a servidores o bases reales** (respuesta del Paso 1a de `project-init`), agregar al `deny`: `"Read(./.env)"` y `"Read(./.env.*)"`. Sigue siendo prudente aunque el código esté en desarrollo. Si es todo local, no se agregan.

### Modo producción (lo aplica `preparar-deploy`)

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "allow": [
      "Read(./**)",
      "Bash(git status)",
      "Bash(git diff *)",
      "Bash(git log *)"
    ],
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./secrets/**)",
      "Read(**/*.pem)",
      "Read(**/*.key)",
      "Read(**/id_rsa*)"
    ],
    "ask": [
      "Read(./brain/files/secure/**)",
      "Edit(./brain/files/secure/**)"
    ]
  }
}
```

Notas:
- Un `Read(./.env.*)` también bloquea `.env.example`; si el agente lo necesita, ajustar la regla.
- **Alcance real de `Read` deny** (según la documentación oficial y una prueba): aplica a las herramientas de archivos del agente —incluidas las de edición y escritura en esa ruta— y a comandos de Bash que reconoce (`cat`, `head`, `tail`, `sed`…); además saca esos archivos del descubrimiento y de los resultados de búsqueda. **No** aplica a un subproceso cualquiera que lee o escribe por su cuenta (un script, `tar`) ni a `grep -r` sin nombrar el archivo. Para bloquear a todos los procesos, activar el sandbox de Claude Code.
- Si el proyecto ya tiene `.claude/settings.json`, **fusionar** las reglas; nunca sobrescribirlo.
- La sintaxis exacta de los comandos en `allow` (`Bash(git diff *)` con espacio y comodín) debe verificarse con la versión de Claude Code instalada: es la parte que más cambia entre versiones.
- Para reducir tokens (lockfiles, `node_modules/`), preferir no leerlos por instrucción en `CLAUDE.md`; no hace falta una regla `deny`, que además impediría leerlos cuando sí hacen falta.

---

## Regla de generación

Al ejecutar `project-init`, generar `.gitignore` (siempre completo) y `.claude/settings.json` (variante de desarrollo) en el mismo paso, **sin sobrescribir** ninguno de los dos si ya existen (fusionar). Si el proyecto no usa la estructura completa (sin `brain/`), omitir las líneas de `brain/files/secure/`. Si el stack no es Python, ajustar las líneas de entorno/dependencias según el lenguaje elegido (ver skill `tooling-roles`).

Cada exclusión nueva se evalúa contra las dos preguntas por separado: "¿se versiona?" y "¿puede el agente leerlo?". El lockfile es el ejemplo: sí se versiona (reproducibilidad) y el agente puede leerlo cuando haga falta.
