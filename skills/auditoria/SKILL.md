---
name: auditoria
description: Corre la auditoría completa de cualquier proyecto con los 5 auditores independientes y genera un informe consolidado. Usar cuando el usuario pide "auditoría", "auditá el sistema", al cerrar una etapa o antes de un deploy.
---
## 0. Preparar
1. Leé CLAUDE.md y ESTADO.md si existen. Anotá en 3 líneas: qué proyecto es, stack (framework, base, pagos, hosting), si es DEMO o producción, y reglas del usuario que no se pueden romper (ej. "no tocar main", "no tocar la base de producción").
2. Buscá el último informe en docs/auditorias/. Si existe, sacá con git log --oneline desde su fecha qué cambió. Si no existe, es la primera auditoría: revisión completa sin comparación.
3. Nombre del informe: docs/auditorias/AAAA-MM-DD.md. Si ya existe uno de hoy, usá -b, -c, -d...

## 1. Lanzar
Lanzá EN PARALELO los subagentes de este plugin: auditor-seguridad, auditor-integridad-datos, auditor-rendimiento, auditor-accesibilidad-ux y auditor-arquitectura-calidad. A cada uno pasale:
- Las 3 líneas del paso 0 y las reglas del usuario.
- Qué cambió desde la última auditoría, para que lo priorice, sin dejar de revisar el sistema completo.
- Los hallazgos abiertos del informe anterior de su área, para que diga cuáles siguen y cuáles se resolvieron.
- Recordatorio: solo lectura, nada de push, migraciones, installs, deploys ni bases reales.
- Que terminen con su sección "Obstáculos encontrados".
Si un auditor no aplica casi nada (ej. integridad en un sitio estático), igual lanzalo: va a responder corto.

## 2. Verificar y unificar
1. Verificá vos contra el código cada hallazgo CRÍTICO y ALTO (y los BLOQUEANTES de accesibilidad). Descartá los falsos positivos y explicá por qué.
2. Juntá los duplicados: si dos auditores encontraron lo mismo, queda uno solo con los dos nombres.
3. Pasá todo a una escala única: CRÍTICO / IMPORTANTE / MENOR.
   - CRÍTICO: pérdida o fuga de datos o plata, seguridad explotable, alguien no puede completar una tarea esencial, o se rompe una regla del usuario.
   - IMPORTANTE: falla real que conviene corregir antes de publicar.
   - MENOR: mejora o deuda técnica.
4. Si algún auditor reporta una clave sin tapar, tapala en el informe.

## 3. Informe
Escribí docs/auditorias/<nombre>.md con:
- Resumen en lenguaje simple (5 líneas máximo, para alguien que no programa).
- Tabla de hallazgos ordenada por gravedad: gravedad, área, archivo:línea, qué pasa, arreglo sugerido, COMPROBADO o SOSPECHA.
- Descartados, con su motivo.
- Comparación con la auditoría anterior: resueltos, siguen abiertos, nuevos, y regresiones (algo que estaba bien y se rompió), marcadas aparte.
- Lo que no se pudo revisar o correr, y por qué (juntá los "Obstáculos encontrados" de los 5).

## 4. Mostrar y esperar
Mostrame el resumen, la cantidad por gravedad y la lista priorizada de críticos e importantes. NO arregles nada hasta que yo lo apruebe.

## 5. Después de arreglar
Corré de nuevo solo los auditores que tenían hallazgos, pasándoles la lista a confirmar, y agregá al mismo informe una sección "Verificación" con qué quedó resuelto y qué no.
