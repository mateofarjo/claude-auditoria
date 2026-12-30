# claude-auditoria

**Español** · [English](#english)

Plugin de Claude Code para auditar proyectos con 5 subagentes de solo lectura y una skill que junta todo en un informe.

## Qué trae
- **`/auditoria`** (skill): lee CLAUDE.md y ESTADO.md, compara con la auditoría anterior, lanza los 5 auditores en paralelo, verifica los hallazgos graves, saca duplicados y escribe `docs/auditorias/AAAA-MM-DD.md`. No arregla nada hasta que lo apruebes.
- **5 subagentes** (`agents/`), todos con `Read, Grep, Glob, Bash`, sin `Edit` ni `Write`, y modelo `sonnet`:
  - `auditor-seguridad`: aislamiento de datos, autorización, sesiones, claves del lado del cliente, pagos, inyección, secretos, dependencias.
  - `auditor-integridad-datos`: stock, dinero, pedidos, turnos, concurrencia, idempotencia, migraciones.
  - `auditor-rendimiento`: queries, bundle, imágenes, Lighthouse, contra un presupuesto.
  - `auditor-accesibilidad-ux`: WCAG 2.2 AA, teclado, celular, usabilidad para el público real.
  - `auditor-arquitectura-calidad`: límites, tests, errores, configuración, documentación, lint y build.

Cada auditor detecta el stack, marca qué puntos aplican, tapa las claves que encuentra y termina con una sección **Obstáculos encontrados**.

## Instalar
```bash
# probarlo sin instalar
claude --plugin-dir ./claude-auditoria

# o desde el repo
/plugin marketplace add mateofarjo/claude-auditoria
/plugin install claude-auditoria@claude-auditoria
```
Después, en tu proyecto: `/auditoria`.

## Seguridad
Los auditores tienen prohibido hacer push, commits, migraciones, installs, deploys o escribir en bases reales. Igual, como cualquier plugin, revisá los archivos antes de instalarlo.

---

## English

Claude Code plugin that audits a project with 5 read-only subagents and a skill that merges their findings into one report.

- **`/auditoria`** skill: reads CLAUDE.md and ESTADO.md, diffs against the previous audit, runs the 5 auditors in parallel, verifies critical findings, removes duplicates and writes `docs/auditorias/YYYY-MM-DD.md`. It fixes nothing until you approve.
- **5 subagents**: security, data integrity, performance, accessibility/UX, and architecture/quality. All read-only (`Read, Grep, Glob, Bash`, no `Edit`/`Write`), running on `sonnet`, each ending with an **Obstacles found** section.

Prompts are in Spanish (rioplatense), aimed at small-business web projects (Next.js, Astro, Supabase, Mercado Pago) and .NET.

Install with `claude --plugin-dir ./claude-auditoria`, or `/plugin marketplace add mateofarjo/claude-auditoria` and then `/plugin install claude-auditoria@claude-auditoria`.

MIT License.
