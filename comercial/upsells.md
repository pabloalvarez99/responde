# Upsells Responde - AH2 (voz) + AK1 (datos) + packs PE

Anexos al core **P1 Bot WhatsApp**. No se venden solos en F1 salvo que el cliente lo pida.  
Precios CLP + IVA. Descuento 10% si se contratan junto al setup P1.

---

## AH2 - Línea telefónica con agente de voz

### Qué es
Número (o tronco existente vía SIP/Twilio) que **atiende llamadas** 24/7: FAQ, calificación, pre-cita, handoff a humano. Mismos playbooks que WhatsApp (`delivery/playbook-prompts.md`) adaptados a turnos de voz.

### Para quién
Clínicas donde **el teléfono sigue vivo** (urgencia, adultos mayores, “mejor llamo”). Complemento del bot WA, no reemplazo.

### Alcance v1
| Incluye | No incluye |
|---------|------------|
| 1 número / 1 clínica | IVR complejo multi-sede |
| Script voz ES-CL + 8 intenciones | Integración Dentalink profunda |
| Agenda: pre-cita o slots si Calendar | Llamadas salientes de cobranza |
| Handoff a celular/admin | Grabación legal sin aviso (hay que configurarlo) |
| 1h ajustes/mes en retainer voz | Marketing outbound |

### Precios
| Ítem | Precio |
|------|--------|
| Setup AH2 | **$590.000** |
| Retainer | **$149.000 / mes** (hasta ~300 min IA; overage cotiza) |
| Bundle P1+AH2 setup | $990k + $590k → **$1.420.000** (sin dto) o **$1.280.000** (−10%) |
| Bundle retainer | $199k + $149k = **$348.000 / mes** |

### Dependencias costo variable
Twilio (o similar) + LLM voice: se repercute o se incluye hasta tope de minutos. Dejar por escrito en SOW.

### Gate para ofrecer
- Ya tienen P1 o diagnostican que **>30% de leads entran por teléfono**.
- No ofrecer en el primer mensaje de research.

### Primer paso técnico (post-pago)
1. Elegir proveedor voz (Twilio + STT/TTS o stack all-in).
2. Portar system prompt de `delivery/playbook-prompts.md` a modo “turnos cortos + confirmación oral”.
3. Evals de voz: subset U01-U03 + B04 de `delivery/evals.md`.

---

## AK1 - Pack protección de datos (Ley 21.719 / prep 2026)

### Qué es
Dejar a la clínica **defendible** en WhatsApp + web + bot: políticas, bases legales, minimización, cláusulas, mini-capacitación 2h. **Partner legal** firma plantillas; tú entregas implementación tech + checklist.

### Para quién
Cualquier clínica con bot, formularios web o agenda digital. Urgente hacia **1 dic 2026** (vigencia Ley 21.719).

### Alcance v1
| Incluye | No incluye |
|---------|------------|
| Diagnóstico de tratamientos de datos (ficha 1-2 páginas) | Auditoría ISO / certificación formal |
| Política de privacidad web + texto WA Business | Defensa en juicio |
| Cláusulas de encargado/tratamiento si usas APIs cloud | DPO external full-time |
| Checklist bot (ver PE-D en `delivery/playbook-prompts.md`) | Redacción de contratos laborales |
| 2h taller al equipo (qué no pedir por chat) | |

### Precios
| Ítem | Precio |
|------|--------|
| Pack AK1 one-shot | **$490.000 - $750.000** (según si ya tienen abogado) |
| Revisión anual | **$250.000** |
| Add-on con P1 (mismo mes) | **$390.000** (precio agresivo de bundle) |

**Regla:** no ejercer abogacía. Contrato: “implementación y plantillas revisadas por [estudio]; no constituye dictamen legal personalizado sin revisión del partner”.

### Gate para ofrecer
- Post-diagnóstico, si usan bot o van a P1.
- Si el dueño pregunta “¿es legal el bot?” → AK1 light.

---

## PE packs (sin bot full)

| Pack | Contenido | Precio |
|------|-----------|--------|
| **PE-A Playbook only** | System + few-shots personalizados + 1h con recepción | $149.000 - $249.000 |
| **PE-C Evals** | Correr `delivery/evals.md` + informe de fallos + fixes | $200.000 - $400.000 |
| **PE-B Taller ½ día** | I1 vertical “WhatsApp + IA en tu clínica” (hasta 8 personas) | $350.000 - $590.000 |

---

## Orden de venta (secuencia)

```
Research 15 min
  → Diagnóstico $99k
    → P1 Bot WA ($990k + $199k/mes)
      → AK1 pack datos (mismo mes o +30 días)
      → AH2 voz (si teléfono duele)
      → PE-B taller equipo (opcional onboarding)
```

Nunca: voz antes de entender el flujo WA.  
Nunca: AK1 sin partner legal si el cliente es cadena/multi-sede grande (subir precio o derivar).

---

## One-liners (para entrevista)

- **AH2:** “El bot de WhatsApp no contesta a quien llama; la línea de voz sí, con el mismo criterio de agenda.”
- **AK1:** “Antes de diciembre 2026 el piso de datos personales sube; dejamos el bot y la web ordenados sin montar un estudio de abogados.”
