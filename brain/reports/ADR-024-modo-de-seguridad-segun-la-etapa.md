# ADR-024 — Modo de seguridad según la etapa: desarrollo por defecto, producción al desplegar

**Estado:** Vigente
**Fecha:** 2026-12-04
**Reemplaza parcialmente a:** ADR-018 (el `deny` completo ya no se genera al inicializar) y matiza ADR-014 (el nivel ASVS alto se aplica al desplegar)

## Contexto

La 0.16.0 hizo que `project-init` generara desde el primer día un `.claude/settings.json` con `deny` para `.env*`, `secrets/**`, llaves y `brain/files/secure/**`, sin ningún `allow`, y `seguridad-por-diseno` proponía ASVS nivel 2 desde el inicio. Al usarlo en un proyecto real (api-valhalla) aparecieron problemas de lectura, escritura y shell durante el desarrollo, y muchos avisos de permisos. Hallazgos del reporte de Freya, verificados contra el plugin:

1. El `deny` completo y la ausencia de `allow` frenan el trabajo diario.
2. **Contradicción interna:** `brain/files/secure/` existe para darle contexto puntual al modelo (documentación externa, manuales), y el `deny` de `Read` sobre esa carpeta impide leerla. El `ask` que este repo usaba era un parche de la misma contradicción.
3. La regla "Code no lee `.env` ni abre túneles" **no viene del plugin**: es del `CLAUDE.md` de ese proyecto. Se corrige allá.
4. Los controles pensados para producción se aplicaban durante el desarrollo, cuando solo entra el humano y no hay agentes autónomos ni scripts que corran solos.

El error de diseño fue tratar la segurización como una propiedad del proyecto desde su nacimiento, cuando es una propiedad de la **etapa**: el riesgo cambia al exponer el sistema, no al crearlo.

## Decisión

1. **Dos modos**, declarados en el `CLAUDE.md` del proyecto con la línea `modo_seguridad: desarrollo | produccion`. El valor por defecto es `desarrollo`.
2. **Modo desarrollo** (lo que genera `project-init`):
   - `deny` mínimo: solo llaves (`*.pem`, `*.key`, `id_rsa*`).
   - `.env`: `deny` **solo si** el humano responde en la entrevista de alcance que apunta a servidores o bases reales. Si es local, queda legible.
   - `brain/files/secure/` legible, sin `deny` ni `ask`. El `.gitignore` sigue evitando que se versione.
   - `allow` básico: lectura del proyecto, `git status/diff/log` y el comando de tests del stack.
   - Controles de código seguro de siempre (consultas parametrizadas, sin secretos en el código, validación en el servidor), con `asvs_nivel` 1.
3. **Modo producción**, aplicado por la skill nueva **`preparar-deploy`**, que el humano invoca al desplegar: `deny` completo, `.env` siempre en `deny`, `secure/` fuera del deploy (con `ask` si queda en el repo), `asvs_nivel` sube al declarado (2 con login o datos personales), revisión del `.gitignore` y `gitleaks`. Sigue siendo una guía, no una puerta (ADR-014).
4. **Migración sin recrear nada** (`project-init/references/migracion-0.17.md`): bajar un proyecto a desarrollo o subirlo a producción editando `settings.json` y una línea de `CLAUDE.md`.
5. **`project-init` hace una entrevista de alcance** (problema, stack, login o datos personales, destino del `.env`), que alimenta el SPEC, el `CLAUDE.md`, `asvs_nivel` y `modo_seguridad`.
6. **El aviso de colisión de `ward`/`keepit`/`housekeeping` pasa a ser silencioso:** solo habla si encuentra un comando local homónimo, y no se ejecuta durante `project-init`.
7. Este repo adopta el modo desarrollo: se elimina el `ask` sobre `secure/` de su `.claude/settings.json`.

## Alternativas descartadas

- **Mantener un solo modo y agregar `allow`:** no resuelve la contradicción de `secure/` ni cambia que los controles de producción corran antes de tiempo.
- **Detectar la etapa automáticamente:** frágil y opaco; es mejor que el humano declare el modo y lo cambie con una skill explícita.
- **Dejar `secure/` con `ask`:** pide autorización en cada lectura de un material cuyo propósito es ser leído.

## Consecuencias

- **Versión 0.17.0** (cambio de comportamiento = versión menor en 0.x).
- Un proyecto en modo desarrollo con `.env` apuntando a servidores reales conserva ese `deny` a propósito: sigue siendo prudente aunque el código esté en desarrollo.
- Los ítems 19, 21 y 23 del SPEC se reformulan; el 23 pasa de "aplicar `deny`" a "llevar cada proyecto al modo que le toca".
- El alcance real de `Read` deny (no cubre subprocesos arbitrarios; para eso, el sandbox) sigue vigente en modo producción.

## Commit

Ver entrada "Sesión — 2026-12-04" en `brain/sesiones.md`.
