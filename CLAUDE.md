# Responde - reglas de agente

Repo de **ejecución comercial**, no de código de producto. Antes de tocar nada, leer `README.md` y `docs/01-revision-plan.md`.

## Regla 0 - Segundo cerebro

Aplica la Regla 0 de FM_HOME: todo trabajo queda documentado en `C:\obsidian-mind`.
Digest de sesión en `work/sessions/YYYY-MM-DD-<cli>.md`. Decisiones no obvias también en `docs/04-decisiones.md` de este repo.

## Regla 1 - Nunca secretos

No escribir **el valor** de ninguna credencial, dato bancario, RUT, token de Meta ni acceso de cliente en este repo, en el vault ni en Notion. Solo el puntero de dónde está.

Todo lo sensible va en `local/`, que está en `.gitignore`. Si algo sensible ya entró a git: **rotar primero, borrar después**, y avisar al capitán antes de borrar cualquier credencial viva.

Datos de pacientes: nunca en el repo, en ninguna forma, ni siquiera anonimizados de ejemplo.

## Regla 2 - No producir más documentos

El modo de falla documentado de este proyecto (`docs/01-revision-plan.md` H0) es escribir colateral en vez de contactar clientes. **Un documento nuevo no es progreso.**

Antes de crear un archivo, preguntarse si el trabajo se puede hacer editando uno existente. Si el capitán pide "algo para ayudar", la respuesta correcta casi siempre es demo, medición o corrección de un doc existente, no un archivo nuevo.

## Regla 3 - No prometer lo que no está medido

Plazos, costos de API, tasas de conversión y márgenes: si no hay número medido, se escribe como supuesto explícito y marcado, nunca como dato. La revisión del plan existe porque los supuestos implícitos no se pueden discutir.

## Regla 4 - No enviar mensajes en nombre del capitán

Los WhatsApp salen de una cuenta personal. El agente prepara, ordena y mide; **no envía**. Tampoco publica en redes ni contacta clínicas.

## Regla 5 - Evals antes de producción

Ningún bot llega a un número real con un caso **P0 de `delivery/evals.md` en rojo**. Sin excepción y sin importar la fecha comprometida. Es un vertical de salud.

## Dónde va cada cosa

| Qué | Dónde |
|---|---|
| Decisión con trade-offs | `docs/04-decisiones.md` (se agrega, no se edita) |
| Riesgo nuevo | `docs/03-riesgos.md` |
| Métrica del embudo | `pipeline/funnel.csv` |
| Métrica de un cliente vivo | `pipeline/dashboard-semanal.csv` |
| Datos de pago, comprobantes, accesos | `local/` (nunca git) |
| Log largo de CLI | vault: `<comando> 2>&1 \| fm log <slug>` |

## Estado que hay que mirar antes de proponer nada

`README.md` §Estado real. Si "mensajes enviados" sigue en 0, esa es la única tarea que importa.
