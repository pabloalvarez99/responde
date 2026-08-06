# 03 - Registro de riesgos

Ordenado por exposición (probabilidad × impacto). Se revisa en los cortes de día 30, 60 y 90.

Escala: probabilidad y impacto de 1 a 5. Exposición = producto.

---

## R1 - No arrancar el outreach · P5 × I5 = 25

**Descripción.** El material está listo desde el 2026-08-01 y no ha salido ningún mensaje. El modo de falla no es que el mercado rechace la oferta: es que la oferta nunca llegue al mercado y el proyecto muera por inanición mientras se siente productivo.

**Señal temprana.** Cualquier semana que cierre con documentos nuevos y cero contactos nuevos.

**Mitigación.** El plan corregido pone el envío como semana 0 bloqueante: nada más empieza hasta que salga. El reloj de 90 días no corre hasta el primer mensaje, así que postergar no compra tiempo, lo gasta.

**Dueño.** Capitán. No es delegable: los mensajes salen de una cuenta personal de WhatsApp.

---

## R2 - El WhatsApp de la clínica es el teléfono de la recepcionista · P4 × I5 = 20

**Descripción.** Migrar un número a WhatsApp Business API lo saca de la app normal del teléfono. En una clínica chica eso es un cambio operativo mayor, y le toca justamente a la persona que ve el bot como una amenaza a su puesto.

**Señal temprana.** En la entrevista, la pregunta "¿quién responde el WhatsApp hoy?" contesta con un nombre de persona y no con un sistema.

**Mitigación.**
1. **Número nuevo paralelo como opción por defecto** en v1: el bot toma un número nuevo que se publica en web, Instagram y Google Business; el número antiguo sigue intacto. Cero disrupción y cero portabilidad.
2. La recepcionista entra al kickoff como aliada. El encuadre es "te saca los mensajes de las 23:00", nunca eficiencia ni reducción de personal.
3. Objeciones específicas cargadas en `comercial/objeciones.md`.

**Riesgo residual.** Un número nuevo parte sin historial, así que las primeras semanas tiene menos tráfico. Se compensa publicándolo en todos los puntos de contacto y con redirección desde el sitio.

---

## R3 - El margen del retainer no existe y se descubre tarde · P3 × I5 = 15

**Descripción.** El retainer de $199.000/mes con tope de 2.000 conversaciones se fijó sin calcular el costo de servirlo. Si el margen es negativo a volumen alto, se descubre con tres contratos ya firmados al precio equivocado, y subir precio a un cliente existente cuesta caro en confianza.

**Señal temprana.** El primer cliente pasa las 800 conversaciones al mes y el costo de Meta más LLM no está medido.

**Mitigación.** Tabla de economía unitaria a 1, 3 y 10 clínicas, llena con datos medidos en el demo, **antes** de firmar el primer P1 (`02-plan-90-dias.md` §Economía unitaria). Definir el tope contractual real en función de ese cálculo y no del número redondo que se escribió.

---

## R4 - Meta atrasa la verificación y el go-live incumple el SOW · P3 × I4 = 12

**Descripción.** El SOW promete 10-15 días hábiles. La ruta crítica pasa por la verificación de Meta Business, que depende de la papelería de la clínica y de los tiempos de revisión de Meta, ambos fuera de tu control.

**Mitigación.**
1. Recorrer el alta completa en cabeza propia, con el demo, y medir el plazo real.
2. Cláusula ya corregida: el plazo corre desde que hay accesos **y** Meta verificado.
3. Ruta de contingencia: arrancar con número nuevo paralelo, que no depende de la verificación de la empresa cliente.

---

## R5 - Volumen insuficiente en clínicas de 1-2 sillones · P3 × I4 = 12

**Descripción.** Si una clínica recibe menos de 5 mensajes nuevos a la semana fuera de horario, el bot no se paga y el cliente lo va a notar en el mes 2. Vender ahí genera una cancelación y un detractor en un gremio donde todos se conocen.

**Señal temprana.** En la calculadora de ROI, M menor a 5 por semana.

**Mitigación.** Ya está en `comercial/calc-roi.md` y es de las mejores decisiones del plan original: **si el volumen no da, se dice y no se vende el bot**. Se ofrece el taller o el pack de playbook. Un no bien puesto protege la reputación local, que es el activo del que depende todo lo demás.

---

## R6 - Sobrecarga de delivery al escalar · P4 × I3 = 12

**Descripción.** El gate del día 90 pide 5 clientes. Con 3 setups concurrentes la carga se va a ~160 horas al mes para una persona sola. El resultado no es no llegar al gate: es entregar mal a los clientes que ya pagaron.

**Mitigación.** Arquitectura multi-tenant desde el cliente 1, donde una clínica nueva es un archivo de configuración y no una construcción. Onboarding en plantilla. Si al día 75 el cliente 3 todavía se siente como obra nueva, se baja el gate a 3 clientes en vez de degradar la entrega.

---

## R7 - Alucinación de precios o de indicación médica · P2 × I5 = 10

**Descripción.** El bot inventa el precio de un implante, o algo que suene a indicación clínica. En salud eso es daño reputacional para la clínica y responsabilidad para ti.

**Mitigación.** Es el riesgo mejor cubierto del plan y hay que mantenerlo así: base de conocimiento cerrada, prohibición explícita en el system prompt, filtro posterior al LLM, y batería de evals con siete casos P0 que deben pasar al 100% antes de producción. **Ningún bot va a producción con un P0 en rojo.** No se negocia por presión de fecha.

---

## R8 - Quema de la lista con un mensaje malo · P3 × I3 = 9

**Descripción.** Coquimbo y La Serena tienen del orden de 120 clínicas reales. Enviar la misma versión de mensaje a todas y que falle deja sin inventario para probar la versión corregida.

**Mitigación.** Presupuesto de quema: máximo 30 destinatarios por versión de mensaje. Si la respuesta va bajo 15%, se reescribe antes de continuar. Las filas de la Región Metropolitana del CSV son banco de práctica, no objetivo de F1.

---

## R9 - Dependencia de una sola persona en operación 24/7 · P3 × I3 = 9

**Descripción.** El cliente espera que un bot que atiende 24/7 tenga soporte 24/7. Una persona sola no puede sostener eso, y prometerlo destruye el negocio por agotamiento.

**Mitigación.** El SLA contractual es de respuesta en 24 horas hábiles, no de 5 minutos, y está por escrito. El bot degrada con gracia: ante cualquier error, mensaje controlado más handoff a humano. Nunca silencio.

---

## R10 - Ejercicio ilegal de la abogacía en la línea AK1 · P2 × I4 = 8

**Descripción.** Vender un pack de cumplimiento de la Ley 21.719 sin partner legal cruza la línea entre implementar y asesorar.

**Mitigación.** No se vende AK1 sin un abogado partner que firme las plantillas. Contrato con la fórmula explícita: implementación y plantillas revisadas por el estudio, no constituye dictamen legal personalizado. Prerrequisito bloqueante: una llamada, pendiente desde el 2026-08-01.

---

## R11 - Commoditización · P3 × I2 = 6

**Descripción.** n8n, la API de Meta y un LLM los tiene cualquiera. Aparecen competidores ofreciendo lo mismo más barato.

**Mitigación.** Vertical único y profundidad: playbook dental, evals de urgencia, manejo de precios sensibles. No competir por precio nunca. El foso es la especificidad y la prueba social local, no el stack.

---

## R12 - Estacionalidad de enero y febrero · P4 × I2 = 8

**Descripción.** El verano chileno es temporada muerta para la venta B2B dental: decisores de vacaciones, clínicas con agenda reducida.

**Mitigación.** Partiendo en agosto quedan unos 4,5 meses útiles. El plan tiene que llegar a diciembre con retainers ya firmados, porque el retainer sí cobra en enero aunque no se venda nada nuevo. Es un argumento más para no seguir postergando la semana 0.

---

## Resumen

| Riesgo | Exposición | Dueño | Estado de mitigación |
|---|---|---|---|
| R1 No arrancar | 25 | Capitán | **abierto, bloqueante** |
| R2 Dueño del WhatsApp | 20 | Agente | mitigado en docs, sin probar en campo |
| R3 Margen del retainer | 15 | Agente | **abierto**, se cierra con el demo |
| R4 Verificación Meta | 12 | Agente | cláusula corregida, plazo sin medir |
| R5 Volumen insuficiente | 12 | Capitán | mitigado (calculadora de ROI) |
| R6 Sobrecarga delivery | 12 | Agente | decisión multi-tenant tomada |
| R7 Alucinación | 10 | Agente | bien mitigado (evals) |
| R8 Quema de lista | 9 | Ambos | presupuesto definido |
| R9 Persona única | 9 | Capitán | SLA por escrito |
| R10 Abogacía | 8 | Capitán | **abierto**, falta la llamada |
| R11 Commoditización | 6 | Agente | mitigado por estrategia |
| R12 Estacionalidad | 8 | Capitán | refuerza la urgencia de R1 |
