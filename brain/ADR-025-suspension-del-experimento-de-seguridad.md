# ADR-025 — Suspender el experimento de segurización y volver a la base 0.15.0

**Estado:** Vigente
**Fecha:** 2026-12-08

## Contexto

Tras la 0.15.0 se fueron sumando mecanismos de seguridad (skill `seguridad-por-diseno`, `preparar-deploy`, reglas `deny` en proyectos, campos de modo y nivel de seguridad, migraciones 0.16 y 0.17). Al usar la versión 0.17 en un proyecto en desarrollo, las restricciones bloquearon flujos que antes funcionaban, con una entrega laboral cerca. Un proyecto en desarrollo falló y evidenció problemas con la última versión del plugin.

## Decisión

1. **Se suspende el experimento de segurización**, por sobreingeniería y por su impacto negativo en la productividad. Su retiro es una decisión deliberada, no un defecto a corregir.
2. **La línea de trabajo vuelve a la base 0.15.0** (rama `recovery/pre-security`, desde `875d2dd`). El plugin instalado del autor pasa de la 0.17.0 a la 0.15.0, cargado desde este repo local.
3. **Nada se pierde:** los commits posteriores quedan en `failed-overengineering-try-later` y el parche de seguridad en `parche-0.17.1`.
4. **Recuperación selectiva, más adelante y con revisión:** convenciones de frontend, accesibilidad, formularios y componentes, organización de boletines en Brain KMS, mejoras de `project-init`, retiro del runtime Gemini, y correcciones de licencias y documentación.
5. **Las restricciones de seguridad descartadas no se reincorporan automáticamente.** Si se retoma el tema, se parte de cero, con alcance mínimo (KISS, YAGNI).
6. **`.claudeignore` se retira** (no bloquea nada; proviene de una propuesta temprana que Anthropic descartó) y **las reglas `deny` que lo reemplazaron no vuelven**. `project-init` dejará de generar `.claudeignore` (ítem 19 de `SPEC.md`).

## Alternativas descartadas

- **Aflojar la 0.17 en caliente:** exigía desarmar mecanismos entrelazados con prisa y sin una base verificable.
- **Mantener la 0.17 y puentearla por proyecto:** deja la fricción activa en todos los proyectos instalados.

## Consecuencias

- El ítem 10 de `SPEC.md` queda **suspendido**, no cerrado.
- Mientras no se publique nada, el plugin instalado se lee en vivo desde este repo: cambiar de rama aquí cambia el plugin en todos los proyectos.
- Los proyectos inicializados con 0.16 o 0.17 pueden conservar restos (reglas `deny`, campos de seguridad en `CLAUDE.md`/`SPEC.md`); su limpieza se hace proyecto por proyecto.
- La recuperación se publicó como **0.17.2** (2026-12-08): fast-forward sobre `origin/main` con el tag `v0.17.2`, sin reescribir historia; quien tenía la 0.17.0 o 0.17.1 actualiza de forma normal.

## Commit

Ver entrada "Sesión — 2026-12-08 — recuperación a la base 0.15.0" en `brain/sesiones.md`.
