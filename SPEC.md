# Suplemento Estrella (repo constructor del plugin)

## Documento de contexto y descubrimientos

<!-- TAMAÑO (ADR-011, reemplaza el tope duro de ADR-006/ADR-008): referencia de 1000 líneas, solo avisa; sin límite por línea. Criterio: ¿lo necesita el agente al abrir la sesión? REEMPLAZAR, no acumular.
     Narrativa → brain/sesiones.md · cerrados → spec/cerrados.md (ID original, ordenado por ID) · header = solo fecha · "Última sesión" = 1 fila ≤ 400 car. · footer = 1 línea ≤ 300 car.
     Pendientes: SOLO en §3. Antes de commitear: revisar consistencia (lista en la skill spec-driven-development); el tamaño solo avisa. -->

**Versión:** 0.17.0
**Última actualización:** 2026-12-04

---

## 1. Problema y objetivo

Suplemento Estrella es un **harness** de desarrollo asistido por agentes de código, distribuido como marketplace/plugin instalable de Claude Code. Este repo es el **constructor** de ese harness — no un proyecto que lo consume, sino el que lo produce y versiona. Existió un runtime para Google Gemini (v0.10.0 a v0.15.0); se retiró en la 0.16.0 (DEP-002).

| Fuente | Qué entrega |
|---|---|
| `.claude-plugin/marketplace.json` | Definición del marketplace instalable (Claude Code) |
| `plugins/suplemento-core/` | Skills, comandos y convenciones — runtime de referencia (Claude Code) |
| `CHANGELOG.md` (raíz) | Registro único de hitos y versiones — ver ADR-002 |
| `LICENSE` (raíz) | MIT — ver ADR-003 |
| `docs/` | Documentación conceptual dirigida a quien instala y usa el harness — completa (`principles`, `decisions`, `glossary`, `conventions` incluidos) |

**Objetivo:** mantener el harness coherente, documentar el porqué de sus propias decisiones de diseño, y que el plugin siga siendo instalable y funcional en proyectos reales.

---

## 2. Estado actual

| Métrica | Valor |
|---|---|
| Skills en `suplemento-core` (Claude Code) | Ver `plugins/suplemento-core/skills/` |
| Marketplace | Registrado y `suplemento-core` instalado en el propio Claude Code del autor |
| Versión del plugin `suplemento-core` (Claude Code) | `0.17.0` (fijada en `plugin.json`, sin publicar; la publicada es la 0.16.0; semver desde 0.10.0, antes solo hash de commit) |
| Última sesión | 2026-12-04 — **0.17.0, segurización al desplegar:** `modo_seguridad` desarrollo/producción y skill `preparar-deploy` (ADR-024), entrevista de alcance en `project-init`, aviso de colisión silencioso y `secure/` legible. Validado con `claude plugin validate`; sin publicar. Pendientes: ítems 24 y 23 |

---

## 3. Pendientes activos

> Lista única: los ítems abiertos existen **solo aquí**. Un ítem conserva su ID hasta cerrarse y el ID no se reutiliza. Al cerrarlo: borrar la fila → insertarla en `spec/cerrados.md` con su mismo ID + fecha + evidencia, en su posición por ID → agregar el ID a "Cerrados".

**Alta**

- _(vacío)_

**Media**

- [ ] **3** — Observar si el control de tamaño sin script basta en uso real; si `SPEC.md` vuelve a degradarse, reabrir la decisión del script (ADR-008)
- [ ] **6** — Probar la oferta de `code-comment-convention` (paso 0a de `ward`/`keepit`) en un proyecto real ya instalado: que se ofrezca una sola vez y que respete el rechazo (ADR-009); puede hacerse junto con el ítem 2
- [ ] **19** — **Para la 0.18.0.** Consulta de `seguridad-por-diseno` cuando corresponda: la skill debe consultarse siempre que se vaya a construir **login o autenticación, CRUD, acceso a bases de datos con datos sensibles o cualquier cosa expuesta a internet**; hoy eso depende solo de la descripción de la skill. Definir cómo se asegura (un paso en `disenar-antes-de-implementar`, una línea en el `CLAUDE.md` del proyecto con `asvs_nivel` y el aviso de lo no cumplido) y probarla cuando aparezca el primer caso real, en vez de buscar un proyecto para probarla (ADR-014). Pendiente menor: leer el proyecto OWASP Agentic Skills Top 10 (repo `OWASP/www-project-agentic-skills-top-10`), que no se leyó
- [ ] **18** — **Para la 0.18.0.** Diseñar el comando **`ketchup`** (*catch up*, ponerse al día), que se corre **de cuando en cuando**, no en cada sesión. Trabaja con las **versiones que funcionan bien en cada proyecto**: `PLUGINS.md` guarda por proyecto las versiones conocidas como buenas (plugin, skills externas, dependencias); `ketchup` compara en solo lectura lo instalado (`claude plugin list`) y lo del proyecto contra esas versiones y contra lo más reciente, informa lo desactualizado o en riesgo y **actualiza solo lo que el humano apruebe**; tras validar que funciona, registra la nueva versión "buena" en `PLUGINS.md`. Es también el mecanismo de actualización de plugins de terceros (ADR-016). **Incluye (ex ítem 26):** revisar la antigüedad de las referencias adaptadas de Modern Web Guidance (la tabla `madurez-funciones.md` y las listas de `frontend-conventions` y `seguridad-web-navegador.md`, instantánea de noviembre de 2026) y regenerarlas contra web-features, BCD y Can I use (ADR-023). Decidir si consulta internet o solo lo local, y cómo se relaciona con NOC-001 y con las dependencias comprometidas de `seguridad-por-diseno`
- [ ] **23** — **Llevar los proyectos ya inicializados al modo que les toca** (ADR-024, `migracion-0.17.md`). Los creados con la 0.16.0 tienen un `deny` completo sin `allow` que estorba en desarrollo, y los anteriores a la 0.16.0 tienen un `.claudeignore` sin efecto. En cada proyecto: crear o fusionar `.claude/settings.json` en la variante que corresponda (`desarrollo` o `produccion`), eliminar `.claudeignore`, agregar `.claude/settings.json`/`settings.local.json` y secretos al `.gitignore`, declarar `modo_seguridad` en `CLAUDE.md` y revisar con `gitleaks` o a mano que no haya secretos versionados. Primer caso: api-valhalla (su `CLAUDE.md` además tiene la regla local "Code no lee .env ni abre túneles", que frena el trabajo autónomo y se revisa allá)
- [ ] **24** — **Publicar la 0.17.0** (incluye las correcciones de la prueba de humo que iban como 0.16.1, `117e731`). Hecho el 2026-11-18: etiqueta `v0.15.0` como punto de retorno y push de `v0.15.0`, `v0.16.0` y `runtime-gemini-0.1.6`. Hecho el 2026-12-04: cambios de la 0.17.0 escritos y validados con `claude plugin validate`. **Falta:** `keepit` (push de `main`), etiqueta `v0.17.0`, `claude plugin marketplace update suplemento-estrella` y `claude plugin update suplemento-core@suplemento-estrella`, reiniciar Claude Code, confirmar con `claude plugin list`, y una **prueba de humo** en una carpeta vacía: `project-init` hace la entrevista de alcance, no deja `{{…}}`, genera `settings.json` en modo `desarrollo` (sin `deny` sobre `secure/`) y no narra el aviso de colisión; `ward` sin colisión no dice nada; `preparar-deploy` pasa a producción y vuelve. Verificar además la sintaxis de los `allow` (`Bash(git diff *)`). Recién después, migrar los proyectos (ítem 23). Punto de retorno: `v0.16.0`
- [ ] **21** — **Sugerido, para la 0.18.0 (ADR-024: solo aplica al modo `produccion`, vía `preparar-deploy`); el autor decide cómo aplicarlo.** Recetas opcionales de control determinista, porque según OWASP una guía sin control es "documentación, no defensa": (a) hooks de Claude Code que bloqueen `rm -rf`, `git push --force`, `reset --hard` y escrituras de `.env`, con falla cerrada; (b) reglas de permisos por carpeta: según la documentación oficial las reglas se evalúan en orden `deny` → `ask` → `allow`, un `deny` no admite excepciones y un `ask` pide autorización al usuario; **una regla `deny` sobre una ruta bloquea también las herramientas Edit y Write ahí (verificado con una prueba)**, pero **no cubre subprocesos arbitrarios** como `tar` o un script. Para `brain/files/secure/`: legible en desarrollo; `ask` en `Read` y `Edit` en producción (ADR-024). (c) Convertir en reglas lo que traía el antiguo `.claudeignore`: secretos en `deny`, ruido sin valor de lectura (`node_modules/`, `.venv/`, `__pycache__/`, `dist/`, `build/`, bases de datos binarias) en `deny` —la documentación dice que `deny` también saca esos archivos del descubrimiento y de las búsquedas, que era el objetivo de ahorrar tokens—, y lo que a veces sí hace falta (lockfiles, logs) sin regla o en `ask` El plugin no incluye scripts (ADR-008): se deja como sugerencia documentada, no impuesta; decidir si va en `seguridad-por-diseno` o en `docs/`
- [ ] **27** — **Para la 0.18.0.** Detectar una carpeta vacía (sin `SPEC.md` ni `brain/`) al abrir la sesión y sugerir `project-init`, porque hoy la skill no se activa sola y el usuario ve solo el texto de ejemplo por defecto de Claude Code. Requeriría un hook de `SessionStart`, que ejecuta un comando: choca con ADR-008 (el plugin no incluye scripts); decidir si basta un hook de una línea sin script o si se descarta
- [ ] **14** — **Sugerido, para la 0.18.0, sin urgencia.** Revisar docs y skills a la luz de los cambios recientes de Claude Code (por ejemplo la skill `doctor`) para detectar pasos manuales o trabas que las herramientas nuevas hacen innecesarias; el autor verá cómo aplicarlo o si queda solo como sugerencia

**Baja / Externo**

- [ ] **9** — Diseñar una memoria propia local para reemplazar a claude-mem: por proyecto (sin mezclar proyectos personales, laborales y privados), con respaldo local en un NVMe de 500 GB (a montar) y/o respaldo externo opcional. Requiere diseño previo (NOC-001)
- [ ] **15** — Revisar con calma (idealmente en un `housekeeping`) skills externas de referencia de ingenieros reconocidos, y dejar el harness pensado para el uso del autor sin volverlo inutilizable si un tercero o un equipo quisiera adoptarlo

Cerrados: 1, 2, 4, 5, 7, 8, 10, 11, 12, 13, 16, 17, 20, 22, 25, 26 _(detalle en `spec/cerrados.md`)_

---

## 4. Reglas críticas — NO NEGOCIABLE

> _Sin reglas críticas registradas todavía. Agregar aquí la primera vez que una decisión de este tipo se tome._

---

## 5. Decisiones que el agente debe recordar siempre

| Decisión | Detalle |
|---|---|
| Este repo usa `project-init` en modo meta | `brain/` documenta decisiones de la metodología en sí, no código de negocio de un proyecto cliente |
| La instancia de Code en este proyecto se llama Tomás | Convención de comunicación (INT-000), no regla técnica. `project-init` ofrece esta elección a todo proyecto nuevo en su Paso 3a |
| Versionado por capas desde 2026-09-11 (histórico) | Core (`SPEC.md`) y Claude Code (`plugin.json`) versionan por su cuenta; hasta la 0.15.0 también el runtime Gemini (`runtime.json`, con `core_version`), retirado en la 0.16.0. Antes: solo hash de commit. Ver ADR-001 y DEP-002 |
| Punto de partida de semver: `0.10.0`, no `1.0.0` ni `2.0.0` | Semver se adoptó ~1.5 semanas antes de este hito, sin serie 0.x/1.x previa real; `0.10.0` refleja pre-1.0/desarrollo activo. No es cálculo retroactivo estricto — ver ADR-001 |
| `CHANGELOG.md` vive en la raíz del repo (único, todas las capas) | Antes vivía en `plugins/suplemento-core/` — decisión obsoleta y reemplazada por ADR-002. Cada entrada cita la versión de su propia capa; el versionado en sí sigue siendo independiente por capa, no lockstep |
| Licencia del repo: MIT | `LICENSE` en la raíz, declarada en `plugin.json`. Excepción: lo derivado de OWASP en `seguridad-por-diseno/references/` va bajo CC BY-SA 4.0 (ver `NOTICE.md`). Ver ADR-003 |
| `plugins/suplemento-core/` es el único runtime mantenido (Claude Code) | Decisión explícita: no se reorganizó Claude Code por simetría — evita romper la instalación activa y la ruta que espera `marketplace.json`. El runtime Gemini se retiró en la 0.16.0 (DEP-002) |
| Sistema `brain/` se llama formalmente **Brain KMS** (Brain Knowledge Management System) | Skill `brain-kms` en Claude Code (desde v0.11.0); el `01-brain-kms.md` de Gemini se retiró con ese runtime. Ver ADR-001 |
| `SPEC.md` se reemplaza, no se acumula; tamaño orgánico | Narrativa → `brain/sesiones.md`, cerrados → `spec/cerrados.md`, "Última sesión" = 1 fila que se sobrescribe. Referencia de 1000 líneas que solo avisa, sin límite por línea; el plugin no incluye scripts. Ver ADR-006, ADR-008 y ADR-011 |
| `ward` guarda (commit local, sin push); `keepit` cierra sesión (commit + push) | Reemplazan a `checkpoint` (deprecado en 0.12.0). `keepit` se llamó `listeilor` hasta 0.13 (ADR-010); `checkpoint` y `listeilor` fueron retirados en 0.15.0 (DEP-001). Un comando local con el mismo nombre tapa al del plugin: revisar `.claude/commands/`. Ver ADR-008 |
| `spec/cerrados.md`: ID original del pendiente, ordenado por ID | Nombre fijo; reemplaza a `spec/completado.md` (deprecado, se conserva). Cerrar por "ya estaba hecho" exige evidencia verificable. Ver ADR-008 |
| `TOASK.md` vive en la raíz del proyecto, no en `brain/` | Archivo operativo junto a `SPEC.md` y `SHAME.md`; `project-init` lo crea ahí. Proyectos anteriores con `brain/TOASK.md` siguen válidos. Ver ADR-007 |
| `code-comment-convention`: el código fuente es la tercera capa de conocimiento | Brain KMS (desarrollador) · `SPEC.md` (agente) · código fuente (ambos). Una limpieza nunca elimina comentarios de decisión, regla de negocio, workaround o seguridad solo porque el código "parece claro". Los proyectos instalados la reciben por oferta única de `ward`/`keepit`, no por migración automática. El ejemplo ExtJS + Supabase de la skill es el origen del problema: no quitarlo. Ver ADR-009 |
| Registro por umbral (`registro: umbral`, por defecto) | Code registra en `brain/` y `SPEC.md` al terminar una tarea que cierre un ítem, tome una decisión registrable o deje conocimiento no recuperable del código; commit local, sin push, avisando después. `keepit` sigue obligatorio y es el único que hace push. Ver ADR-012 |
| `housekeeping` limpia con calma, con informe y aprobación | Lo dispara solo el humano; revisa en solo lectura `SPEC.md`/`spec/`, `brain/` y plugin/docs/runtimes, y aplica solo lo aprobado (commit local, sin push). Ver ADR-013 |
| `seguridad-por-diseno` es una guía, no una puerta | Aplica controles por tipo de cambio (OWASP Top 10:2025, ASVS 5.0, ASI 2026, STRIDE, SSDF) y avisa al terminar lo que no pudo cumplir; no bloquea commits. Nivel `asvs_nivel` en `CLAUDE.md` (1 por defecto). La lista ASI se contrastó con tres fuentes secundarias; falta el PDF original (ítem 19). Ver ADR-014 |
| Runtime Gemini retirado (2026-11-18) | `runtimes/gemini-antigravity/` e `install-gemini.sh` se borraron del repo; respaldo local en `brain/files/secure/runtime-gemini-antigravity-0.1.6.tar.gz` (no se versiona) y etiqueta git `runtime-gemini-0.1.6`. Ver DEP-002 (reemplaza al congelamiento de ADR-017) |
| `.claudeignore` no sirve; se usan reglas `deny` | Claude Code ignora `.claudeignore` (documentación oficial de permisos). Los secretos se protegen con `.gitignore` y con `permissions.deny` de `Read` en `.claude/settings.json`, que cubre las herramientas de archivos y comandos como `cat`, pero no scripts (para eso, el sandbox). Ver ADR-018 |
| Guías de frontend propias; sin depender de Modern Web Guidance (2026-11-18) | `frontend-conventions/references/` (8 archivos) y `seguridad-por-diseno/references/seguridad-web-navegador.md` adaptan todas las categorías útiles de esa fuente (Apache-2.0, atribuida en `NOTICE.md`); el plugin ya no se recomienda: ejecuta `npx @latest` en cada consulta y recopila telemetría. Solo se recomiendan funciones de los tres motores y la tabla de madurez envejece (ítem 26). Ver ADR-021, ADR-022 y ADR-023 |
| `frontend-conventions`: parcial de template + `@layer`, BEM solo para nombres (2026-11-18) | Se dejó de mandar un `styles.css` de `@import` (cadena de requests) y BEM ya no se usa para controlar la especificidad; se agregó la sección de plataforma web moderna. Contraste con Modern Web Guidance. Ver ADR-020 |
| Los boletines viven en `brain/reports/` (2026-11-18) | La raíz de `brain/` solo guarda `index.md` y `sesiones.md`; los proyectos anteriores a la 0.16.0 pueden seguir con el diseño plano (no mezclar en un mismo proyecto). `housekeeping` propone la migración. Ver ADR-019 |
| Segurización según la etapa (2026-12-04) | `modo_seguridad: desarrollo` por defecto: `deny` solo de llaves (más `.env` si apunta a servidores reales), `allow` básico, `brain/files/secure/` legible. La skill `preparar-deploy`, que invoca el humano, aplica el `deny` completo y sube `asvs_nivel` al desplegar. La regla "no leer .env" de api-valhalla es de ese proyecto, no del plugin. Reemplaza parcialmente a ADR-018. Ver ADR-024 |
| La 0.16.0 se publica sin los cambios restrictivos (2026-11-18) | Los ítems 14, 18, 19 y 21 (`ketchup`, consulta obligatoria de la skill de seguridad, hooks y reglas `ask`/`deny`, revisión con herramientas nuevas) son más restrictivos que las mejoras de skills hechas hasta ahora y quedan para la **0.18.0** (la 0.17.0 se dedicó a la segurización por etapa, ADR-024) (el proyecto sigue en 0.x: un cambio de comportamiento es una versión menor, no un parche). La migración de proyectos (ítem 23) la hace el autor caso a caso, y la publicación (ítem 24) al final |
| Terminología: "harness", no "brújula" | El eufemismo quedó corto para comunicar qué es la herramienta; se usa el término técnico en documentación de cara al usuario |

---

## 6. Stack tecnológico

| Componente | Tecnología | Versión |
|---|---|---|
| Formato | Markdown (skills, docs) + JSON (manifests de plugin) | — |
| Distribución | Claude Code plugin marketplace | — |
| Control de versiones | Git + GitHub (`OrcaCl/suplemento-estrella`) | — |

---

## 7. Componentes / módulos implementados

| Componente | Módulo | Estado |
|---|---|---|
| Marketplace | `.claude-plugin/marketplace.json` | Registrado |
| Plugin core (Claude Code) | `plugins/suplemento-core/` | v0.17.0 escrita y validada, sin publicar (ítem 24); publicada: v0.16.0 |
| Skill project-init | `plugins/suplemento-core/skills/project-init/` | Vigente — usada para inicializar este mismo repo |
| Skill preparar-deploy | `plugins/suplemento-core/skills/preparar-deploy/` | Nueva en 0.17.0 (ADR-024) |

---

## 8. Referencias a spec/

| Archivo | Contenido |
|---|---|
| [`spec/roadmap-skills.md`](spec/roadmap-skills.md) | Backlog vivo de la metodología — lo que el autor necesita + lo que el agente sugiere |
| [`spec/datos.md`](spec/datos.md) | Convenciones, diccionarios, anexos |
| [`spec/historial.md`](spec/historial.md) | Retirado — ver `brain/sesiones.md` |
| [`spec/cerrados.md`](spec/cerrados.md) | Archivo único de ítems cerrados: ID original + fecha + evidencia, ordenado por ID |

---

_SPEC.md — v0.17.0. Última actualización: 2026-12-04._
