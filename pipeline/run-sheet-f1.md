# F1 Run sheet - ejecutar ahora (15-25 min)

**Fecha objetivo:** hoy  
**Follow-up automático:** +4 días  
**Tu WA:** +56 9 9364 9604  
**Landing:** https://responde-dental.pages.dev  

## Opción rápida (recomendada)

Abre en el navegador (doble click o arrastra al Chrome/Edge):

```
pipeline/f1-send.html
```

1. Click **Abrir WA** en orden 3→9 (1-2 red personal a mano; 10 Maps).
2. Envía desde **tu** cuenta.
3. **Marcar enviado** en la misma página.
4. Vuelve acá y pega fecha en CSV (abajo).

---

## Orden exacto

| # | Clínica | WA | Acción |
|---|---------|-----|--------|
| 1 | Red personal Coquimbo | (tú) | Msg warm `10-mensajes-listos` §1 |
| 2 | Red / referido Serena | (tú) | Igual |
| 3 | CIO Dental | 56954151843 | f1-send / msg 3 |
| 4 | Vitalité | 56956458459 | msg 4 |
| 5 | Sindempart | 56972566578 | msg 5 |
| 6 | Estética Oral | 56934592215 | msg 6 |
| 7 | Innova Clinic | 56931161257 | msg 7 |
| 8 | HadaDent | 56991073044 | msg 8 |
| 9 | Huanhualí 303 | 56971356882 | msg 9 |
| 10 | Maps 1-3 sillones | (Maps) | Template msg 10 |

**No enviar hoy:** RedSalud, UnoSalud, CumbreDental (cadenas).

---

## Si preguntan “¿de qué se trata?”

```
Estoy mapeando el flujo real de WhatsApp en dentales de la zona: quién responde, de noche qué pasa, cuántas citas se escapan.

En 15 min solo hago preguntas. Si al final les sirve, hay un diagnóstico de 1 semana ($99.000) que mide fugas y propone un bot de agenda; si no, al menos se llevan el mapa. Sin compromiso del bot.
https://responde-dental.pages.dev
```

## Si agendan 15 min

Ofrece **2 slots concretos** (rellena antes de enviar el batch):

- **A:** _______________  
- **B:** _______________  

Guion: `comercial/outreach.md`  
Demo bot: mostrar el **sandbox** (Clínica Demo, número propio). No se instala nada en el número de la clínica sin pago. Si el sandbox aún no existe, es la tarea #3 del plan (`docs/02-plan-90-dias.md` §Demo).

## Si piden pagar diagnóstico

Plantilla transferencia: `comercial/cobro.md` (completa banco/RUT **antes** del primer sí).

---

## CSV - tras el batch

En `pipeline/prospectos.csv`, filas 1-7 y 13-15:

| Campo | Valor |
|-------|--------|
| `estado` | `contactado` |
| `fecha_contacto` | YYYY-MM-DD de hoy |
| `fecha_followup` | hoy + 4 |
| `siguiente_paso` | Esperar respuesta / follow-up |

---

## Checklist cierre (2 min)

- [ ] 10 enviados (o documentar por qué &lt;10)
- [ ] CSV actualizado
- [ ] 2 slots libres en tu calendario esta semana
- [ ] Datos reales de transferencia en `local/pago.md` (fuera de git y **fuera del vault**; ver `comercial/cobro.md`)
- [ ] Fila cargada en `pipeline/funnel.csv` con la versión de mensaje usada

## Cuando termines

Escribe aquí o en el chat: **`f1 sent N/10`** + capturas de respuestas si las hay.  
Siguiente turno agente: follow-ups, priorizar dolor, armar pipeline de entrevistas.
