# Objeciones frecuentes - respuestas cortas

| Objeción | Respuesta |
|----------|-----------|
| "Es caro $99k" | Es 1 limpieza/evaluación de ticket medio; te devuelve un mapa con plata en juego. Si no hay fuga, te lo digo y no vendemos bot. |
| "Es caro $990k" | 1-2 pacientes de tratamiento medio lo pagan. Retainer $199k es menos que media jornada de recepción. |
| "Ya tengo secretaria" | Perfecto: el bot le quita la noche y el copy-paste; ella se queda con lo humano. |
| "Probamos un chatbot y fue malo" | Los genéricos inventan precios y no agendan. Acá hay playbook dental, urgencias y handoff; se prueba con evals antes de prod. |
| "Mis pacientes son mayores / llaman" | WA igual crece; si el teléfono duele, hay línea de voz (AH2) después del diagnóstico. |
| "No quiero que la IA diagnostique" | **Prohibido** en el system prompt. Solo agenda y FAQ; la clínica manda. |
| "Datos de pacientes" | No pedimos fichas. Minimización más opt-out; pack legal AK1 si quieren formalizar. |
| "Después lo vemos" | OK. ¿Te dejo el follow-up en 2 semanas o lo cerramos aquí? |
| "Mándame info" | Landing más 3 bullets; mejor 15 min. Link: responde-dental.pages.dev |
| "¿Eres de Santiago?" | Trabajo el vertical dental con foco Coquimbo/La Serena; remoto más visita si calza. |
| "¿Garantizas X citas?" | No. Garantizo implementación del flujo y medición; el volumen depende de tu demanda. |
| "Hazlo gratis y vemos" | El diagnóstico es la prueba paga. Piloto con diagnóstico sin costo solo 1 vez, como design partner y con caso público (ver `docs/04-decisiones.md` D-006). |

---

## Las tres del número de WhatsApp (críticas, preguntarlas tú antes de que las pregunten)

Estas nacen del riesgo R2: en la mayoría de las clínicas chicas el WhatsApp es **el teléfono de una persona**, no un sistema. Si esto no se resuelve en la entrevista, aparece en el kickoff y mata el piloto.

| Objeción | Respuesta |
|----------|-----------|
| **"¿Me van a quitar el WhatsApp que usamos?"** | No. Partimos con un **número nuevo** para el bot, que publicamos en tu web, Instagram y Google. El número de siempre queda igual, en el mismo teléfono, funcionando igual. |
| **"¿Y si prefiero usar el número que ya tienen mis pacientes?"** | Se puede, pero hay que decirlo claro: ese número pasa a la API de WhatsApp y **deja de abrirse en la app del celular**. Es un cambio real de operación. Mi recomendación es partir con número nuevo, ver los resultados 4 semanas, y recién ahí decidir si vale la pena migrar. |
| **"¿Esto reemplaza a mi recepcionista?"** | No, y no me conviene que lo creas. El bot toma los mensajes de las 23:00 y el domingo, que hoy nadie contesta, y le pasa a ella los que necesitan una persona. Ella deja de hacer copy-paste de horarios y se queda con lo que sí requiere criterio. De hecho me gustaría que esté en la reunión de partida: es quien mejor sabe qué preguntan los pacientes. |

**Regla de manejo.** La recepcionista tiene poder de veto informal sobre el piloto. Se la trata como aliada desde el primer día: entra al kickoff, opina sobre el playbook, y el encuadre es "te sacamos la noche", nunca eficiencia ni ahorro de personal.

---

## Ancla de precio en voz alta

"Si de noche se les escapan aunque sea 2 citas al mes de $80.000 a $150.000, el retainer ya tiene sentido; el setup es la puesta a punto."

## Regla de honestidad

Si en la calculadora de ROI el volumen de mensajes nuevos fuera de horario es menor a 5 por semana, **el bot no se paga y hay que decirlo**. Se ofrece taller o pack de playbook, o no se vende nada. En un gremio chico de 120 clínicas, un cliente mal vendido que cancela al mes 2 cuesta más que la venta.
