---
name: preparar-deploy
description: Endurece un proyecto al momento de desplegarlo — pasa `modo_seguridad` de desarrollo a producción, genera el `deny` completo en `.claude/settings.json`, sube `asvs_nivel` al previsto, revisa el `.gitignore` y busca secretos con `gitleaks`. Úsala solo cuando el humano diga que va a desplegar, pase a producción, publique o pida "preparar el deploy" o "endurecer el proyecto"; también para volver a modo desarrollo si lo pide. No se aplica durante el desarrollo ni al inicializar un proyecto.
---

# Preparar deploy

La segurización de carpetas, archivos y permisos corresponde al momento de **exponer** el sistema, no al de construirlo (ADR-024). Durante el desarrollo solo entra el humano; al desplegar cambia el riesgo. Esta skill hace ese cambio de forma explícita y reversible.

Es una **guía, no una puerta** (como `seguridad-por-diseno`): propone, muestra el diff y avisa lo que no pudo cumplir; el humano aprueba antes de escribir. Solo la dispara el humano; Code nunca la aplica por su cuenta.

## Cuándo no usarla

- Al inicializar un proyecto o mientras se desarrolla: `project-init` ya deja el modo `desarrollo`.
- Para un cambio puntual de permisos: editar `.claude/settings.json` directamente.

## Pasos

Antes de escribir nada, mostrar el resumen de lo que cambiaría y esperar confirmación.

1. **Leer el estado actual:** `modo_seguridad` y `asvs_nivel` en `CLAUDE.md`, y `.claude/settings.json`. Si no existe `modo_seguridad`, el proyecto es anterior a la 0.17.0: tratarlo como `desarrollo` y seguir la guía `project-init/references/migracion-0.17.md`.
2. **Preguntar lo que no se sepa** (de a una pregunta): ¿qué se va a desplegar y dónde?, ¿hay login, datos personales o datos sensibles?, ¿hay agentes de IA o scripts que correrán solos en el entorno? (si los hay, aplican las reglas ASI de `seguridad-por-diseno`).
3. **`.claude/settings.json` → variante de producción** de `project-init/references/ignore-files-templates.md`: `deny` completo (`.env`, `.env.*`, `secrets/**`, llaves) y `ask` sobre `brain/files/secure/**`. **Fusionar**, nunca sobrescribir: conservar los `allow` propios del proyecto.
4. **`CLAUDE.md`:** `modo_seguridad: produccion` y `asvs_nivel` al previsto (1 base · 2 con login o datos personales · 3 sistemas críticos). Si el nivel sube, avisar qué controles nuevos exige `references/asvs-5.md` de `seguridad-por-diseno`.
5. **`.gitignore`:** comprobar que tiene los patrones de secretos de la plantilla (`.env*`, `*.pem`, `*.key`, `id_rsa*`, `credentials*.json`, `secrets/`, `.claude/settings.local.json`, `brain/files/secure/*`). Agregar los que falten.
6. **Buscar secretos versionados:** `gitleaks detect` si está instalado; si no, `git ls-files` y revisión a ojo de `.env`, claves y credenciales. Si aparece uno, **detenerse y avisar**: hay que rotarlo, no solo borrarlo del repo.
7. **`brain/files/secure/`:** avisar que no debe viajar en el deploy (excluirlo del paquete o de la imagen) y revisar que su contenido no se haya versionado.
8. **Cerrar con el aviso de lo no cumplido:** una línea por control que quedó fuera o no aplica (por ejemplo "sin sandbox: `deny` no cubre scripts que abren archivos por su cuenta"). Lo relevante se registra como ítem en la §3 de `SPEC.md` y la decisión, si corresponde, como ADR.
9. **Commit por ruta** de `CLAUDE.md`, `.claude/settings.json` y `.gitignore` (nunca `git add -A`), siguiendo `documentation-convention`.

## Volver a desarrollo

Si el humano lo pide (por ejemplo, para una nueva etapa de pruebas en local): invertir los pasos 3 y 4 con la variante de desarrollo de la plantilla, conservando el `deny` de `.env` si apunta a servidores reales. El `.gitignore` no se relaja nunca.

## Alcance real de las reglas

`deny` de `Read` cubre las herramientas de archivos del agente y comandos de Bash como `cat`; **no** cubre un script o `tar` que lean por su cuenta ni `grep -r` sin nombrar el archivo. Si el entorno corre agentes autónomos o scripts de terceros, recomendar el sandbox de Claude Code.

## Relación con otras skills

- **`seguridad-por-diseno`:** define los controles y los niveles; esta skill decide cuándo se endurecen.
- **`project-init`:** deja el proyecto en `desarrollo` y trae las plantillas de ambos modos.
- **`documentation-convention`:** el commit y el registro de la decisión siguen su umbral.
