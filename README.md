# Responde

Agencia de implementación de agentes de IA sobre WhatsApp para **clínicas dentales** de Coquimbo y La Serena.
Ejecución de la idea **A1** (primera de 120, nota 4,45) del portafolio `ideas-creativas-negocios`.

> **Nombre de trabajo.** Sin marca registrada ni SpA hasta el primer cliente a precio full.

---

## Estado real (2026-08-06)

| | |
|---|---|
| Materiales comerciales | **listos** (oferta, SOW, playbook, evals, landing) |
| Prospectos listados | **81** (Coquimbo, La Serena, banco RM) |
| Landing | live en https://responde-dental.pages.dev |
| **Mensajes enviados** | **0** |
| **Conversaciones** | **0** |
| **Ingresos** | **$0** |

El reloj de los 90 días **no ha partido**. Parte con el primer mensaje enviado, no con la fecha de este repo.

## Qué hacer hoy

Cuatro ítems, unas 3 horas en total. Nada más empieza hasta que estén cerrados.

1. **Enviar los 10 mensajes.** Abrir `pipeline/f1-send.html` en el navegador, seguir el orden de `pipeline/run-sheet-f1.md`. **25 minutos.** Es el único ítem cuyo incumplimiento invalida todo lo demás.
2. **Datos de cobro reales** en archivo local, fuera del vault (`comercial/cobro.md`). 20 min.
3. **Dos bloques de 30 min** en el calendario de esta semana para entrevistas.
4. **Bios de LinkedIn e Instagram** desde `comercial/bios-y-contenido.md`. 10 min.

Al terminar: avisar `f1 sent N/10` y cargar la fila en `pipeline/funnel.csv`.

---

## Por dónde empezar a leer

| Si quieres | Lee |
|---|---|
| Entender el negocio | `docs/00-tesis.md` |
| **Saber qué está mal en el plan** | **`docs/01-revision-plan.md`** |
| Saber qué hacer y cuándo | `docs/02-plan-90-dias.md` |
| Saber qué puede matarlo | `docs/03-riesgos.md` |
| Saber por qué se decidió algo | `docs/04-decisiones.md` |

La revisión crítica es el documento central de este repo. Resume así:

> El plan estaba sobre-documentado y sub-ejecutado: 32 archivos de venta y cero contactos. Los tres defectos que más importan son que la lista de 81 prospectos es aritméticamente insuficiente para el gate que se propuso, que no existe demo, y que nadie modeló quién es el dueño real del WhatsApp de la clínica.

Once hallazgos con corrección propuesta, y una lista de lo que está bien y no hay que tocar.

---

## Estructura

```
docs/         tesis, revision critica, plan 90 dias, riesgos, decisiones
comercial/    oferta, one-pager, outreach, guion, objeciones, SOWs, ROI, cobro
delivery/     arquitectura, playbook de prompts, evals, onboarding, n8n/
pipeline/     prospectos.csv, funnel.csv, dashboard, geo, mensajes, run sheet
web/          landing, calculadora de ROI
local/        NO versionado: datos de pago, comprobantes, carpetas de cliente
```

## Precios ancla

Diagnóstico **$99.000** · P1 bot **$990.000** + **$199.000**/mes · AH2 voz $590k + $149k · AK1 datos $390k-$750k

## Reglas que no se negocian

1. **No se envía a producción con un caso P0 de las evals en rojo.** Ni por presión de fecha.
2. **No se construye código de producción de cliente** antes de diagnóstico pagado o piloto firmado. El demo sandbox es la única excepción.
3. **No se baja el precio para cerrar.** Si el volumen de la clínica no da, se dice y no se vende.
4. **Nunca datos bancarios, tokens ni credenciales** en este repo, en el vault ni en Notion. Solo el puntero de dónde están.
5. **Un solo vertical** hasta tener 5 clientes.

## Relación con otros repos

- `ideas-creativas-negocios` - archivo de la investigación: 120 ideas, matriz, contexto Chile 2026, y `a1-agencia-ia/` como snapshot histórico de cómo se llegó acá. **Congelado**: los cambios operativos van en este repo.
- Segundo cerebro `C:\obsidian-mind` - digests de sesión y decisiones, según la Regla 0 de FM_HOME.
