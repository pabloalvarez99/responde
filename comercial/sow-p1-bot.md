# SOW - Paquete 1 Bot agenda WhatsApp

Completar `[ ]`. Usar post-diagnóstico o si piden bot directo (preferible tras el $99k).

---

## Partes
- **Proveedor:** [ ] · WA +56 9 9364 9604
- **Cliente:** [Clínica] · representante [ ]

## Objeto
Diseño, implementación y puesta en marcha de un agente de WhatsApp para atención y pre-agendamiento de la clínica, con handoff a humanos y recordatorios básicos.

## Precio
- **Setup:** $990.000 CLP
- **Retainer:** $199.000 CLP / mes (mes a mes; aviso 15 días)
- **Forma de pago setup:** [100% anticipado | 50% inicio + 50% go-live]
- **Retainer:** desde el mes del go-live (prorrateo opcional)

## Número de WhatsApp (definir en la firma, no después)

Marcar una:

- [ ] **Opción A - número nuevo (recomendada).** El proveedor habilita un número nuevo para el bot. La clínica lo publica en su web, Instagram y Google Business. **El número histórico de la clínica no se toca** y sigue funcionando en el teléfono de siempre.
- [ ] **Opción B - migrar el número existente.** El número actual pasa a WhatsApp Business API. La clínica declara entender que **ese número deja de poder usarse en la aplicación normal de WhatsApp** y que el cambio afecta la operación diaria de quien lo atiende hoy.

## Plazo

**10-15 días hábiles**, contados desde que se cumplan **ambas** condiciones:

1. La clínica entregó los accesos e insumos del kickoff (número, textos, horarios, precios permitidos, calendario, celular de handoff), y
2. La cuenta de Meta Business de la clínica está **verificada** (solo aplica a la Opción B; la Opción A no depende de esto).

Si la verificación de Meta se extiende por causas ajenas al proveedor, el plazo se suspende y se ofrece arrancar por Opción A sin costo adicional. El proveedor informa el estado por escrito cada 3 días hábiles mientras la verificación esté pendiente.

## Incluye (setup)
1. Conexión a WhatsApp Business API (Cloud o BSP acordado)
2. Flujos: FAQ, calificación, pre-cita y slots, urgencia, handoff, opt-out
3. Playbook ES-CL personalizado a la clínica
4. Integración de agenda v1 (Google Calendar o bridge de planilla)
5. Batería de evals de seguridad y negocio antes de producción
6. 1 hora de capacitación al equipo (incluye a quien atiende el WhatsApp hoy)
7. Dashboard semanal v0

## Incluye (retainer)
- Hasta [ ] conversaciones/mes (definir con la tabla de economía unitaria; overage a cotizar)
- 1 hora/mes de ajustes de flujos
- Monitoreo de errores críticos en horario hábil, **SLA de respuesta 24 horas hábiles**
- Cambios menores de textos y horarios

## Métrica del servicio y renovación

La métrica acordada es **citas o pre-citas agendadas por el bot**, reportada en el dashboard semanal.

- Se reporta semanalmente desde el go-live.
- A la semana 4 se revisa en conjunto y se decide continuidad.
- La clínica puede aportar un conteo simple de 7 días previos al go-live (mensajes nuevos, respondidos en menos de 1 hora, agendados) como contexto. **Ese conteo es referencial y no es la métrica del contrato**: la métrica es la producida por el bot.

## No incluye
- Campañas outbound o Meta Ads
- Integración profunda con software dental sin API disponible
- Línea de voz (AH2) y pack legal de datos (AK1); cotizan aparte
- Contenido de redes o gestión de reseñas
- Más de 1 número de WhatsApp
- Costos de Meta, Twilio o APIs de terceros (se transparentan; tope acordado en el kickoff)

## Deberes del cliente
- Accesos y respuestas en 48 horas hábiles o menos
- Un interlocutor único
- No compartir el webhook ni los tokens
- Aprobar el go-live por escrito
- Designar el celular de handoff y confirmar quién lo atiende

## Confidencialidad
Misma lógica que el diagnóstico: no se publica el caso sin OK escrito, no se piden fichas clínicas, minimización de datos.

## Aceptación
Pago más "acepto SOW P1 Responde [fecha]" por WhatsApp o correo.

| | Proveedor | Cliente |
|--|-----------|---------|
| Nombre | | |
| Fecha | | |
| OK | | |
