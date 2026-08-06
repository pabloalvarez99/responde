# 02 - Plan corregido: 90 días

Reemplaza a `05-plan-de-accion.md` y a `17-roadmap-30-60-90.md` del repo de ideas. Incorpora las correcciones de `01-revision-plan.md`.

**Regla que gobierna todo el documento:** el reloj de los 90 días **no parte hoy**. Parte el día en que sale el primer mensaje. Mientras no salga, el día es el día 0 otra vez.

---

## Qué cambió respecto del plan anterior

| Tema | Antes | Ahora | Por qué |
|---|---|---|---|
| Gate día 30 | 3 diagnósticos pagados | **1 pago o 3 sí-verbales con fecha** | H1: 81 prospectos no dan para 3 pagos en frío |
| Canal principal | WhatsApp frío | **referido y presencial primero**, frío como relleno | H1: la ventaja de la geo estaba sin usar |
| Demo | ninguna, se explica leyendo un doc | **bot sandbox en número propio** | H2: el producto se vende solo al verlo |
| Medición | gates agregados | **embudo instrumentado por paso** | H5: un gate agregado no dice qué se rompió |
| Primer cliente | solo pagando $99k | **dos vías: pago o design partner** | H1: sin caso de éxito la conversión fría es casi nula |
| Número WhatsApp | migrar el de la clínica | **número nuevo paralelo por defecto** | H4: migrar rompe el teléfono de la recepcionista |
| Arquitectura | por cliente | **multi-tenant desde el cliente 1** | H7: si no, 5 clientes es imposible |
| Plazo del SOW | 10-15 días post-pago | **post-pago Y Meta verificado** | H3: la verificación no la controlas |
| Métrica de renovación | antes/después | **citas agendadas por el bot** | H8: la línea base no es obtenible |

---

## Semana 0 - Desbloqueo (esta semana, 3 horas en total)

Nada de lo que sigue empieza hasta que estos cuatro ítems estén cerrados. Son todos del capitán.

- [ ] **Enviar los 10 mensajes.** `pipeline/f1-send.html`, orden del run sheet. 25 minutos. Es el único ítem cuyo incumplimiento invalida el plan entero.
- [ ] **Datos de cobro reales**, en archivo local fuera del vault (ver `comercial/cobro.md`). 20 minutos. Sin esto no se puede cobrar un sí.
- [ ] **Dos bloques de 30 min** bloqueados en el calendario de esta semana para entrevistas.
- [ ] **Bios de LinkedIn e Instagram** pegadas desde `comercial/bios-y-contenido.md`. 10 minutos. El prospecto va a mirar el perfil antes de responder.

Y en paralelo, del agente:

- [ ] **Bot demo sandbox** con clínica ficticia, en número de prueba de Meta. 1-2 días. Ver §Demo.

---

## Días 1-30 - De cero a la primera plata

### Objetivo

Una primera venta, de la vía que sea. No "tres diagnósticos pagados".

### Las dos vías, en paralelo

**Vía A - Diagnóstico pagado ($99.000).** La preferida. El pago es la señal de dolor. Se ofrece a todo prospecto que muestre dolor en la entrevista.

**Vía B - Design partner.** Para **una sola clínica**, la de mejor perfil, si al día 20 la vía A no cerró: diagnóstico sin costo a cambio de tres compromisos escritos:

1. Cuatro semanas de colaboración real, con un interlocutor asignado.
2. Métricas publicables (antes y después, sin datos de pacientes).
3. **El piloto del bot no es gratis.** Setup con descuento máximo de 20%, retainer a precio full.

La vía B no es rebaja, es compra de prueba social. Sin un caso de éxito la conversión fría se queda cerca de cero, y el caso de éxito es lo que hace que la vía A funcione con el prospecto 20 al 80. Se usa **una vez**. Si alguien está dispuesto a pagar, no se usa.

### Semana a semana

| Semana | Foco | Salida esperada |
|---|---|---|
| 1 | Batch de 10 más 5 referidos o presenciales. Demo lista. | 15 contactados, 3-5 respuestas |
| 2 | Entrevistas de 15 min. Demo en vivo a quien muestre interés. Ofrecer diagnóstico a los de más dolor. | ≥4 entrevistas, ≥2 ofertas hechas |
| 3 | Segundo batch de 15, con el mensaje ya corregido por lo aprendido. Cerrar el primer diagnóstico. | 1 pago **o** 3 sí-verbales con fecha |
| 4 | Entregar el primer informe. Pitch de P1 sobre el informe. | Propuesta P1 enviada |

### Gates del día 30

| Métrica | Umbral | Si no se cumple |
|---|---|---|
| Contactados | ≥25 | el problema es de ejecución, no de mercado |
| Tasa de respuesta | ≥15% | reescribir el mensaje antes de seguir quemando lista |
| Entrevistas realizadas | ≥6 | el problema es la propuesta de reunión, no la oferta |
| Ofertas de diagnóstico hechas | ≥4 | falta dolor o falta pedir la venta |
| **Pagos, o sí-verbales con fecha** | **1 pago o 3 sí** | activar vía B |

Cada umbral apunta a un remedio distinto. Ese es el objetivo del diseño (H5).

### Prohibido en los primeros 30 días

- Construir el bot de producción "por si acaso".
- Abrir Santiago, salvo que Coquimbo y La Serena estén agotadas de verdad.
- Escribir un documento comercial nuevo. Los que hay sobran.
- Contactar a más de 30 prospectos con la misma versión de mensaje sin medir.

---

## Días 31-60 - Primer bot vivo

| Foco | Gate |
|---|---|
| 1-2 pilotos P1, precio full o -20% máximo si el caso es público | bot funcionando en un número real |
| Batería de evals en verde antes de producción | 7/7 de los P0, ≥10/12 de los P1 |
| Dashboard semanal entregándose a la clínica | 4 semanas seguidas sin fallar |
| Testimonio y número de citas del bot | prueba social capturada |
| Ofrecer AK1 si ya hay bot y aparece la pregunta legal | 0-1 pack |

**Métricas del día 60:** ≥1 piloto en vivo, ≥1 mes de retainer cobrado, acumulado ≥ $99k más setup.

**Criterio de muerte, día 60.** Cero pagos totales, en cualquiera de las dos vías, y menos de 5 entrevistas con dolor ≥4: se detiene Responde dental. Se evalúa estética o se activa E3.

**Ajuste antes de matar.** Si hay diagnósticos pagados pero ningún P1 vendido, el defecto es la oferta o el precio del setup, no el mercado. Se ajusta y se dan 30 días más. Matar en ese escenario sería tirar la validación que sí se consiguió.

---

## Días 61-90 - Que el cliente 5 cueste la mitad que el cliente 2

| Foco | Gate |
|---|---|
| 3 clínicas en retainer | run-rate ≥$500k/mes |
| Onboarding repetible sobre plantilla multi-tenant | setup <12 días |
| Referidos: pedir dos intros por cliente, tocar el gremio | 1 intro/mes |
| Dos casos documentados con permiso escrito | one-pager actualizado |
| Formalizar giro o SpA si hay volumen | boleta o factura estable |

**Gate para escalar:** ≥5 clientes pagando, MRR ≥$800k, <10 h por cliente al mes.

**Advertencia sobre este gate (H7).** Con 5 clientes y 3 setups en el mismo mes la carga se va a 160 horas y no cierra para una persona sola. Solo es alcanzable si la plataforma es multi-tenant desde el cliente 1 y el onboarding está en plantilla. Si al día 75 el setup del cliente 3 todavía se siente como una construcción nueva, **el gate correcto es 3 clientes, no 5**, y se baja sin culpa.

**No hacer a los 90 días sin run-rate:** marketplace de prompts, SaaS genérico, expansión multi-vertical simultánea.

---

## Demo sandbox (H2)

Corre en paralelo a la semana 0. Es del agente, no del capitán.

**Alcance:** clínica ficticia "Clínica Demo Elqui", número de prueba de Meta Cloud API, KB inventada, flujo completo de saludo, calificación, oferta de hora, urgencia y handoff.

**Reglas:**
- Datos ficticios. Ningún dato de ninguna clínica real.
- No se instala en el número de nadie. Se muestra, se conversa, se cierra.
- Sirve como demo de venta **y** como banco de pruebas de las evals.

**Entregable secundario, que vale más que el primario:** el registro medido de cuánto tarda de verdad el alta de WhatsApp Business API, de punta a punta. Ese número corrige la promesa del SOW con evidencia en vez de con optimismo.

---

## Economía unitaria (H6, deuda a saldar antes del primer contrato)

Llenar con datos medidos en el demo. No firmar P1 con esta tabla vacía.

| Ítem | 1 clínica | 3 clínicas | 10 clínicas |
|---|---|---|---|
| Ingreso retainer | $199.000 | $597.000 | $1.990.000 |
| Meta, conversaciones de servicio | | | |
| Meta, plantillas de utilidad (recordatorios) | | | |
| Tokens LLM | | | |
| n8n, hosting, monitoreo | | | |
| **Margen bruto** | | | |
| Horas propias reales | | | |
| **Margen por hora** | | | |

Preguntas que la tabla tiene que contestar:

1. ¿A cuántas conversaciones al mes el retainer de $199.000 deja de tener margen? Ese número es el techo real del tope contractual, no el 2.000 que se escribió sin calcular.
2. ¿Los recordatorios de cita (plantillas facturables) se incluyen o se cobran aparte?
3. ¿A cuántos clientes el tiempo propio, y no el costo de API, se vuelve la restricción? Esa es la cifra que define cuándo hay que subir precio o contratar.

---

## Régimen de revisión

- **Semanal, 15 min:** actualizar `pipeline/funnel.csv`, mirar la tasa de cada paso y decidir qué se corrige.
- **Días 30, 60 y 90:** revisar contra los gates de arriba y escribir la decisión en `docs/04-decisiones.md`.
- **Cada vez que se cambie el mensaje de outreach:** versionarlo. No se compara la versión B contra la A si no quedó registrado cuántos recibieron cuál.

## Los errores caros que siguen vigentes

Del plan original, porque siguen siendo correctos:

1. Construir plataforma antes del tercer piloto. Los pilotos se hacen con n8n más la API de WhatsApp, no con producto propio.
2. Bajar el precio para cerrar. Quien no paga $99.000 de diagnóstico no va a pagar $990.000 de setup.
3. Trabajar por exposición o por equity en vez de por plata.
4. Tomar un segundo vertical antes de tener 5 clientes en el primero.
5. Formalizar SpA, marca y oficina antes del primer cliente. En Chile formalizar toma un día; el primer cliente es lo difícil.

Y uno nuevo, que es el que efectivamente ocurrió:

6. **Escribir un documento más en vez de mandar el mensaje.**
