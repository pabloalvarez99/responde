# 01 - Revisión crítica del plan A1 / Responde

**Fecha:** 2026-08-06
**Objeto:** plan heredado de `ideas-creativas-negocios/a1-agencia-ia` (32 archivos, 2026-08-01/02)
**Método:** lectura completa del material comercial, de delivery y de la matriz de 120 ideas; contraste de las metas declaradas contra la aritmética del embudo y contra el estado real de ejecución.

Esta revisión no discute la elección de la idea. A1 con vertical dental está bien elegida y bien argumentada en `00-tesis.md`. Lo que se revisa es **el plan de ejecución**, y ahí hay defectos concretos.

---

## Veredicto en una línea

> El plan está sobre-documentado y sub-ejecutado. Tiene 32 documentos de venta y **cero contactos hechos**. Los tres defectos que más importan son: la lista de prospectos es aritméticamente insuficiente para el gate que se propuso, no existe demo, y nadie modeló quién es el dueño real del WhatsApp de la clínica.

---

## H0 - El defecto de fondo: se construyó infraestructura de venta en vez de vender

**Evidencia.** Al 2026-08-06, cinco días después de crear el plan:

| Métrica | Plan | Real |
|---|---|---|
| Materiales comerciales | listos | **32 archivos, ~150 KB** |
| Prospectos listados | 50 | **81** |
| Mensajes enviados | 10 el día 1 | **0** |
| Conversaciones | 15 en semana 2-4 | **0** |
| Diagnósticos pagados | 3 al día 30 | **0** |
| Ingresos | $99k al día 30 | **$0** |

El plan se protege explícitamente del error clásico ("Prohibido 30d: construir bot prod por si acaso", `05-plan-de-accion.md` §Lo que NO hacer #1). Pero cayó en el primo hermano del mismo error: **producir colateral se siente como avanzar y no lo es**. Un SOW no leído por nadie, una tabla de objeciones nunca dicha en voz alta y un playbook de prompts sin cliente son inventario, no tracción.

**Agravante temporal.** El kill criteria del roadmap corre "a 60 días", pero el reloj real de F1 solo parte cuando sale el primer mensaje. Cinco días de calendario ya se consumieron sin que el reloj que importa haya arrancado. Y hay una fecha dura más adelante: **enero-febrero en Chile es temporada muerta dental** (vacaciones, decisores fuera). Partiendo outreach la semana del 2026-08-10 quedan unos 4,5 meses útiles (agosto a diciembre) antes de esa ventana. Cada semana de demora no se recupera después, se come el margen de maniobra contra el verano.

**Corrección.** Congelar la producción de documentos. La única salida válida de este estado es *mensajes enviados*. Ver `02-plan-90-dias.md` §Semana 0.

---

## H1 - La lista de 81 prospectos es insuficiente para el gate de 3 diagnósticos pagados

Este es el hallazgo más duro porque es aritmética, no opinión.

`comercial/outreach.md` declara el embudo objetivo: **50 contactados → 15 conversaciones → 5 con dolor fuerte → 3 diagnósticos pagados**. Eso implica 30% contacto→conversación y 60% dolor→pago.

El 30% de respuesta a WhatsApp con un mensaje de investigación (no pitch) es alcanzable en Chile: WhatsApp convierte mucho mejor que el correo frío. El problema está aguas abajo. Un desconocido, sin caso de éxito, sin marca y sin demo, pidiendo **$99.000 por adelantado** a una clínica pyme: 60% de cierre no es optimista, es fantasía.

Rangos honestos para un vendedor frío sin prueba social:

| Paso | Plan implícito | Rango realista |
|---|---|---|
| Contactado → responde | 30% | 20-35% |
| Responde → toma la llamada de 15 min | (no modelado) | 40-50% |
| Llamada → dolor real y decisor presente | 33% | 20-30% |
| Dolor → paga $99k por adelantado | 60% | **20-40%** |

Multiplicando el escenario central: `81 × 0,27 × 0,45 × 0,25 × 0,30 ≈ **0,74 diagnósticos pagados**`.
Escenario optimista (extremo alto de cada paso): ≈ 2,9. Escenario pesimista: ≈ 0,15.

**Traducción:** con 81 prospectos, el resultado esperado del batch completo es **entre cero y un diagnóstico pagado**. El gate F1 pide tres. La lista no da para el gate, y peor: el gate se declarará fallido por falta de inventario, no por falta de mercado. Se matará una idea buena con un experimento mal dimensionado.

**Correcciones (las tres, no una):**

1. **Dimensionar la lista al gate.** Para 3 diagnósticos pagados a tasas centrales hacen falta ~330 contactos. Coquimbo/La Serena no tiene 330 clínicas dentales. Conclusión que el plan nunca sacó: **el gate de 3 pagos en 30 días no es alcanzable solo con outreach frío en esta geo.**
2. **Cambiar la mezcla de canal, no solo el volumen.** La ventaja declarada de la geo (`pipeline/geo-coquimbo.md`: "puedes visitar la clínica; confianza sube vs 100% remoto") está listada como argumento y nunca convertida en táctica. La visita presencial y el referido tienen tasas 3-5× las del frío. Deberían ser el canal principal, no el punto 4 de la lista de prioridades.
3. **Bajar el gate a lo que mide de verdad.** El gate correcto al día 30 no es "3 pagos", es **"1 pago o 3 sí-verbales con fecha"**, que es exactamente lo que ya dice el roadmap en la semana 3 y que después el gate del plan 05 contradice. Los dos documentos están en desacuerdo entre sí; gana el más honesto.

---

## H2 - No hay demo, y eso mata la conversión antes de que empiece

`delivery/arquitectura.md` §8 decide: no hay código de producción hasta diagnóstico pagado o piloto firmado. **Para producción de un cliente eso es correcto** y hay que mantenerlo.

Pero se sobre-corrigió. `pipeline/run-sheet-f1.md` instruye: *"Demo bot (si piden ver algo): explicar con `playbook-prompts.md` - no instalar nada aún."* Es decir: se le vende un bot de IA, a alguien que nunca vio uno, **leyéndole un documento**. El producto se vende solo en 30 segundos de interacción y se está eligiendo describirlo con palabras.

**Corrección: bot demo sandbox, en número propio, con clínica ficticia.**

- 1-2 días de trabajo, n8n + número de prueba de Meta Cloud API, costo ~$0.
- KB de "Clínica Demo", no de un cliente. No es trabajo de cliente, no viola la regla de no construir producción.
- Se reutiliza en cada prospecto para siempre. Es el activo de venta con mejor ratio esfuerzo/retorno de todo el plan.
- **Beneficio secundario que vale más que el primario:** obliga a recorrer el alta de WhatsApp Business API una vez, en cabeza propia, antes de habérsela prometido a alguien que pagó. Ver H3.

Regla que sí hay que conservar: el demo se muestra, no se instala. Nada toca el número de la clínica sin pago.

---

## H3 - El plazo de "10-15 días hábiles" está sin validar y su ruta crítica no es tuya

`comercial/oferta.md` y el SOW de P1 prometen puesta en marcha en **10-15 días hábiles post-pago**. `delivery/arquitectura.md` §5 desglosa el plan día a día y asigna los días 1-2 a "WABA, número, webhook".

Nadie ha ejecutado nunca ese paso. La verificación de Meta Business para una empresa chilena depende de documentación de la empresa (rol único, comprobante de dirección, coincidencia del nombre legal) y del tiempo de revisión de Meta. Puede salir en 48 horas o tardar semanas si los papeles de la clínica no cuadran. **Está fuera de tu control y está dentro de tu promesa contractual.**

Es un pasivo sin techo puesto debajo de una firma. Si el cliente pagó $990.000 y el go-live se atrasa tres semanas por una verificación de Meta, el problema es tuyo aunque la causa no lo sea.

**Correcciones:**

1. Recorrer el alta de WABA **esta semana** con datos propios (sale gratis con el número de prueba y es el mismo trámite del H2).
2. Cambiar una línea del SOW: de *"10-15 días hábiles post-pago"* a **"10-15 días hábiles desde que la clínica entrega accesos Y su Meta Business está verificado"**. Ya aplicado en `comercial/sow-p1-bot.md`.
3. Ofrecer siempre la ruta de contingencia: si la verificación se atrasa, arranca con número nuevo paralelo (ver H4), que no depende de la papelería de la clínica.

---

## H4 - Nadie modeló quién es el dueño del WhatsApp. Es el riesgo #1 de delivery y no aparece en 32 archivos

En clínicas dentales chicas el WhatsApp de la clínica es, muy a menudo, **el teléfono personal de la recepcionista** o un equipo compartido con WhatsApp normal (ni siquiera Business). Migrar ese número a WhatsApp Business API tiene una consecuencia que casi nadie anticipa: **el número deja de poder usarse en la app normal de WhatsApp del teléfono**.

Para la clínica eso no es un detalle técnico, es un cambio operativo mayor. Y para la recepcionista es peor: le estás tomando el número que usa a diario y, encima, llegas presentando algo que suena a que la reemplaza.

**La recepcionista es un gatekeeper con poder de veto y no está modelada en ninguna parte del plan.** No aparece en `comercial/objeciones.md`, ni en el guion de entrevista, ni en el mapa de stakeholders del onboarding (que le asigna "1h de training" y nada más). Es la persona que contesta el WhatsApp al que le vas a escribir para venderle esto.

**Correcciones (ya aplicadas en los archivos):**

1. **Patrón "número nuevo paralelo" como default de v1**, no como excepción: número nuevo para el bot, publicado en web/IG/Google Business, el número viejo sigue intacto en el teléfono de siempre. Cero disrupción, cero trámite de portabilidad, arranque inmediato. Es el mismo patrón de "anillo de seguridad" que la investigación de AH2 ya identificó como el que cierra ventas en voz; nunca se trasladó a WhatsApp.
2. **Tres objeciones nuevas** en `comercial/objeciones.md`: el número, la recepcionista, y "¿me deja de funcionar el WhatsApp?".
3. **La recepcionista entra al kickoff** como aliada y se le posiciona el bot como "te saca los mensajes de las 23:00", no como eficiencia. Si ella está en contra, el piloto muere en la semana 2 por sabotaje pasivo.

---

## H5 - Los gates miden resultados y no diagnostican causas

Los gates actuales son binarios y de resultado: 50 prospectos → 3 pagos → 1 renovación. Entre "prospecto" y "pago" hay cinco transiciones ocultas. Cuando el gate falle, **no habrá forma de saber qué paso se rompió**, y la decisión de matar o pivotear se tomará a ciegas.

Es exactamente el error que el vault ya tiene documentado en otro dominio: *"comparar el estado de hoy contra el código nuevo no mide el cambio, mide el cambio más toda la historia"*. Un gate agregado tiene el mismo defecto: mide todo junto y no aísla nada.

**Corrección: instrumentar el embudo por paso** con umbrales por paso, en `pipeline/funnel.csv`. Si responde el 30% pero nadie toma la llamada, el problema es la propuesta de reunión. Si toman la llamada pero nadie paga, el problema es la oferta o el precio. Si nadie responde, el problema es el mensaje o la lista. Son tres diagnósticos distintos con tres remedios distintos y el gate agregado los confunde en uno solo.

**Presupuesto de quema de lista (nuevo, no existía):** ningún mensaje se envía a más de 30 de los 81 prospectos sin medir. Si la respuesta va bajo 15%, se reescribe antes de seguir. Si no, se quema el estanque entero con una versión mala y después no quedan clínicas para probar la versión buena. En una geo de ~120 clínicas totales, la lista es un recurso agotable y el plan la trata como infinita.

---

## H6 - El retainer no tiene P&L. Se está fijando el precio ancla de los próximos 10 clientes a ciegas

`comercial/oferta.md` fija retainer en $199.000/mes con "hasta 2.000 conversaciones/mes". `delivery/arquitectura.md` §4 lista los costos variables como "orden de magnitud" y **nunca los calcula**.

Lo llamativo es que la disciplina existe en la casa: la investigación de AH2 (voz) sí hizo el ejercicio y encontró la alerta honesta de que a $0,20 por minuto real el volumen se come el margen. **Ese mismo rigor nunca se aplicó al producto core.** Se auditó el upsell y se dejó sin auditar el negocio principal.

Variables que faltan cuantificar:

- Precios vigentes de Meta por categoría de mensaje. Las conversaciones iniciadas por el paciente (servicio) y las plantillas de utilidad **no cuestan lo mismo**, y los recordatorios de cita del paquete son plantillas, es decir, la parte facturable. Verificar el pricing vigente de Meta para Chile antes de comprometer el tope de 2.000.
- Tokens de LLM por conversación real, medidos, no estimados.
- n8n, hosting, monitoreo.
- **El costo que nadie cuenta: tu tiempo.** El retainer incluye "1 hora/mes de ajustes". En los meses 1 y 2 de un cliente nuevo eso son 3-4 horas reales. A 5 clientes, el mes 1 de cada uno se solapa con la operación de los demás.

**Corrección:** modelar el P&L del retainer a 1, 3 y 10 clínicas **antes de firmar la primera**. El precio que se le pone al cliente 1 ancla a los clientes 2-10 y no se sube retroactivamente sin costo político. Plantilla en `02-plan-90-dias.md` §Economía unitaria.

---

## H7 - El gate del día 90 es aritméticamente imposible para una persona sola

Gate declarado: **≥5 clientes, MRR ≥$800k, <10h por cliente al mes.**

La cuenta, si los clientes 3, 4 y 5 aterrizan en el mes 3:

| Concepto | Horas/mes |
|---|---|
| Retainer 5 clientes × 10h | 50 |
| 3 setups nuevos × ~30h reales | 90 |
| Outreach de la cohorte siguiente | 20-30 |
| **Total** | **160-170 h** |

Solo, vendiendo y entregando en paralelo. No cierra.

El plan intuye bien el remedio ("el cliente 5 debe costar la mitad de horas que el cliente 2") pero **no propone ningún mecanismo** para lograrlo. El mecanismo existe y es una decisión de arquitectura: **n8n multi-tenant, donde una clínica nueva es un archivo de configuración (KB, horarios, precios, número de handoff), no una construcción nueva.**

Esa decisión hay que tomarla **en el cliente 1**, cuando cuesta ~20% extra de esfuerzo. Tomarla en el cliente 3 significa reescribir tres implementaciones. `delivery/arquitectura.md` no mencionaba multi-tenancy en ninguna parte; ya se agregó como §9.

Es la decisión técnica de mayor apalancamiento del plan entero, y es la diferencia entre que 5 clientes sea posible o imposible.

---

## H8 - La promesa se mide contra una línea base que no se puede obtener

La promesa vendible es "recuperamos citas". Para probarla hace falta un antes y un después.

Pero `comercial/informe-diagnostico.md` obtiene la línea base con "export de chat / revisión asistida / pantallazo guiado". En la práctica: los exports de WhatsApp Business son por conversación, manuales y tediosos. **Una clínica con 500 chats no va a exportar nada.** Sin línea base no hay antes/después, y sin antes/después la renovación del retainer en el mes 2 queda sujeta a una sensación, no a un número.

**Corrección doble:**

1. **Línea base barata que una recepcionista sí puede hacer:** 7 días de una hoja de conteo de una línea (mensajes nuevos / respondidos en menos de 1h / agendados), más el conteo de mensajes recibidos fuera de horario, que se lee directo del teléfono sin exportar nada.
2. **Cambiar la métrica contractual.** Lo que renueva el retainer debe ser **citas agendadas por el bot**, un número que el propio bot produce y que no depende de datos que el cliente no puede entregar. `pipeline/dashboard-semanal.csv` ya es el artefacto correcto; falta ascenderlo a métrica del contrato. Ya reflejado en `comercial/sow-p1-bot.md`.

---

## H9 - El mejor gancho de venta en frío está guardado como upsell

`comercial/upsells.md` trata AK1 (pack de protección de datos, Ley 21.719) como un upsell posterior a P1. Y la matriz de 120 ideas, en su patrón #2, dice literalmente: *"Regulación nueva = demanda por decreto"*.

La tensión es obvia una vez que se ve. La ley entra en vigencia el **1 de diciembre de 2026**, a unos cuatro meses de hoy. Vender un bot es vender un *deseo*: el dentista puede decir "después lo vemos" y no pasa nada. Vender cumplimiento es vender una *fecha*: no se puede decir "después lo vemos" cuando hay un plazo legal encima.

Además, para redactar la política hay que **mapear los flujos de datos de la clínica**, que es exactamente lo mismo que hace el diagnóstico de $99.000, pero cobrado a $390.000-$750.000.

**Corrección medida, sin reventar el foco.** No cambiar de negocio. Probar **dos ganchos en el mismo batch de outreach** y dejar que la tasa de respuesta decida: gancho A "pierdes pacientes de noche" (actual), gancho B "el 1 de diciembre cambia el piso de datos personales y tu WhatsApp y tu web están dentro". Es un A/B de mensaje, cuesta cero, y respeta la regla de un solo vertical.

**Prerrequisito bloqueante:** una llamada con un abogado partner. Está listada como pendiente humano desde el 2026-08-01 y no ha ocurrido. Sin partner no se vende AK1: la línea entre implementar y ejercer la abogacía no se cruza.

---

## H10 - Higiene: defectos chicos, arreglo barato

Encontrados al recorrer los 32 archivos. Ninguno es estratégico; todos erosionan la confianza en el material.

| # | Defecto | Estado |
|---|---|---|
| 1 | `27-posicionamiento.md` está **vacío (0 bytes)** y el índice lo lista como si existiera | no se migró |
| 2 | `INDEX.md` referencia `31-landing-deploy.md`, que **no existe** | no se migró |
| 3 | `08-cobro` apunta a `D:\obsidian-mind\...`; el vault activo es `C:\obsidian-mind` desde el 2026-08-02 (`LAYOUT.md`) | corregido |
| 4 | Ese mismo archivo manda los datos bancarios **al vault**, que se espeja a Notion. Cuenta y RUT no son credenciales en sentido estricto, pero son datos que no deben salir de la máquina | corregido: archivo local fuera del vault |
| 5 | `prospectos.csv` tiene 81 filas y las columnas de tracking (`estado`, `fecha_contacto`, `dolor_score`) **completamente vacías**. Es una lista, no un tracker; no hay fuente única de verdad del pipeline | resuelto vía `pipeline/funnel.csv` |
| 6 | La landing está publicada y **nada mide** visitas ni clics al botón de WhatsApp | pendiente, 15 min |
| 7 | La fila de ejemplo del dashboard está fechada 2026-08-04, anterior a un soft launch que no ocurrió | corregido |
| 8 | El precio de $99.000 no declara tratamiento tributario. Con boleta de honorarios hay retención y el neto **no es** $99.000. Verificar la tasa vigente 2026 y decidir si el precio es bruto o neto | pendiente, decisión del capitán |

---

## Lo que está bien y no hay que tocar

Para que la crítica no se lea como que hay que rehacer todo. Esto es material bueno y se conserva tal cual:

- **La elección de idea y de vertical.** El argumento de `00-decision.md` es sólido: dental paga por WhatsApp, ticket alto, dolor medible, delivery liviano. La geo Coquimbo/La Serena es una ventaja real y poco explotada.
- **La disciplina de no construir producto antes de vender.** Es la regla correcta. El H2 la matiza (demo sandbox), no la deroga.
- **`delivery/evals.md`.** Una batería de evals con severidad P0/P1/P2 y casos de urgencia médica, **antes** de tener un cliente, es más rigor del que tienen la mayoría de las agencias de IA con clientes en producción. Es un diferenciador vendible: se puede mostrar en la entrevista.
- **El playbook de prompts** con guardrails de no diagnosticar y no inventar precios. Es el riesgo real del vertical y está bien atacado.
- **La regla del diagnóstico pagado como señal de dolor.** Es correcta. El H1 discute el *volumen* que se necesita para que funcione, no el principio.
- **La honestidad de la calculadora de ROI**: rangos en vez de un número heroico, y la instrucción explícita de decirle al cliente que no compre si el volumen no da. Eso es lo que hace que un caso de éxito sea defendible después.

---

## Prioridad de corrección

Ordenado por costo de no hacerlo.

| # | Acción | Esfuerzo | Bloquea |
|---|---|---|---|
| 1 | **Enviar los 10 mensajes** (H0) | 25 min | todo lo demás |
| 2 | Datos de cobro reales en archivo local (H10-4) | 20 min | cobrar el primer sí |
| 3 | Bot demo sandbox en número propio (H2) | 1-2 días | conversión de toda entrevista |
| 4 | Recorrer alta WABA propia y medir el plazo (H3) | incluido en #3 | la promesa del SOW |
| 5 | Objeción del número + patrón paralelo (H4) | hecho | el cierre del piloto |
| 6 | Instrumentar el embudo (H5) | hecho | diagnosticar el fallo |
| 7 | P&L del retainer (H6) | 2 h | el precio de 10 clientes |
| 8 | Decidir multi-tenant antes del cliente 1 (H7) | decisión, hecha | el gate del día 90 |
| 9 | Llamada con abogado partner (H9) | 1 llamada | la línea AK1 |

Los ítems 5, 6 y 8 ya están aplicados en este repo. Los ítems 1, 2, 3, 4, 7 y 9 requieren al capitán.

---

## Nota de método

Todas las tasas de conversión de H1 son **supuestos explícitos**, no datos. Ese es justamente el punto: el plan original tenía supuestos implícitos y por eso no se podían discutir. Quedan escritos para que el primer batch real los reemplace con números medidos. La primera semana de outreach vale más que esta revisión entera.
