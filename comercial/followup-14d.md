# Secuencia follow-up 14 días (post-msg research)

Asume Mensaje 1 = research ya enviado (`10-mensajes-listos` / F1).  
No spamear: máx 3 toques en 14 días si no responden.

| Día | Si no hay respuesta | Canal | Texto |
|-----|---------------------|-------|-------|
| 0 | Envío research | WA | (ya listo) |
| 4 | Follow-up suave | WA | §A |
| 10 | Cierre de ciclo | WA | §B |
| 14 | Stop | - | Mover CSV `sin_respuesta`; reactivar a los 60d solo si batch nuevo |

Si responden “no interesa”: `estado=descartado`, no insistir.  
Si “después”: `fecha_followup=+14d`, una sola vez.

---

## §A - Día 4

```
Hola, te escribí hace unos días sobre la atención por WhatsApp en la clínica.
¿Te acomoda un rato corto el [A] o el [B]?
Si no es tema, me dices y no molesto más.
```

## §B - Día 10

```
Último mensaje: sigo armando el mapa de WhatsApp en dentales de Coquimbo/La Serena.
Si en algún momento les sirve un diagnóstico de 1 semana (fugas + precio de bot), avísame.
Éxito con la clínica.
```

## §C - Respondieron pero ghostearon la call

```
Hola [nombre], quedamos en [día] y no pudimos conectar.
¿Lo movemos a [A] o [B], o lo dejamos para otro mes?
```

## §D - Post-entrevista, no deciden diagnóstico

```
[nombre], te dejo el resumen de lo que escuché: [1-2 dolores].
El diagnóstico express ($99.000) aterriza números y un precio fijo de implementación; se descuenta del setup en 30 días.
¿Lo hacemos esta semana o lo aparcamos?
```

## §E - Pagaron, kickoff

```
Comprobante ok, gracias. Kickoff [día hora] (15-45 min).
Necesito: quién administra el WA, horarios, y si usan Google Calendar u otra agenda.
```

---

## Estados CSV recomendados

`pendiente` → `contactado` → `entrevistado` → `diagnostico_ofrecido` → `diagnostico_pagado` → `piloto` → `retainer` | `descartado` | `sin_respuesta`
