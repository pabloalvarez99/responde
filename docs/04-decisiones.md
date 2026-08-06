# 04 - Registro de decisiones

Una entrada por decisión no obvia. Formato: contexto, decisión, alternativas descartadas, consecuencia.
Las decisiones se agregan, no se editan. Si una se revierte, se escribe una nueva que la supersede.

---

## D-001 · Ejecutar A1 con vertical único dental

**Fecha:** 2026-08-01 · **Estado:** vigente

**Contexto.** 120 ideas evaluadas en matriz ponderada. A1 primera con 4,45; I1 segunda con 4,30; E3 y otras a 4,20.

**Decisión.** Ejecutar A1 con **un solo vertical**: clínicas dentales. I1 (taller) se usa como oferta de entrada, no como negocio separado. E3 (ChileArrienda) queda en reserva si A1 no valida en 60 días.

**Alternativas descartadas.** "Pymes en general" (no es un mercado); inmobiliarias primero (ciclo de lead más largo, ROI más lento de demostrar pese a la sinergia con ChileArrienda); tres verticales en paralelo (mata el foco y el boca a boca gremial).

**Consecuencia.** Todo el material comercial se especializa en dental. Cambiar de vertical cuesta reescribir el playbook y las evals, no solo el discurso.

---

## D-002 · Geo Coquimbo y La Serena, no Santiago

**Fecha:** 2026-08-01 · **Estado:** vigente

**Decisión.** Foco en la conurbación Coquimbo-La Serena. Ovalle como plan B regional. Las filas de la Región Metropolitana del CSV son banco de expansión y práctica de mensaje, no objetivo.

**Razón.** Se puede visitar la clínica, la competencia local es casi nula y el boca a boca gremial es más rápido que en Santiago.

**Consecuencia.** El estanque es chico, del orden de 120 clínicas. Es un recurso agotable y se administra con presupuesto de quema (ver D-008).

---

## D-003 · No construir producto antes de vender

**Fecha:** 2026-08-01 · **Estado:** vigente, matizada por D-005

**Decisión.** Ningún código de producción hasta que haya diagnóstico pagado o piloto firmado. Los pilotos se hacen con n8n más la API de WhatsApp, no con producto propio.

**Consecuencia.** El material comercial tiene que ser suficiente para vender con confianza sin nada instalado. Matizada por D-005: la demo sandbox no es producción.

---

## D-004 · El diagnóstico se cobra, no se regala

**Fecha:** 2026-08-01 · **Estado:** vigente, ampliada por D-006

**Decisión.** $99.000 por adelantado, descontables del setup si contratan en 30 días.

**Razón.** El pago es la señal de dolor real. Quien no paga $99.000 no va a pagar $990.000.

**Consecuencia.** La conversión en frío es más baja que regalando, y hay que aceptarlo. La respuesta correcta al volumen bajo es más y mejores prospectos, no bajar el precio.

---

## D-005 · Construir un bot demo sandbox en número propio

**Fecha:** 2026-08-06 · **Estado:** nueva

**Contexto.** El plan vendía un bot de IA a gente que nunca vio uno, leyéndole un documento (`01-revision-plan.md` H2).

**Decisión.** Construir un bot demo con clínica ficticia en un número de prueba propio. No es producción de cliente, no viola D-003.

**Alternativas descartadas.** Video grabado (menos convincente, no responde preguntas del prospecto); instalar en la clínica antes del pago (viola D-003 y regala el trabajo); seguir sin demo (deja la conversión donde está).

**Consecuencia.** 1-2 días de trabajo. Se reutiliza en cada prospecto para siempre. Entrega además la medición real del plazo de alta de WhatsApp Business API, que es lo que corrige la promesa del SOW (ver D-009).

---

## D-006 · Dos vías al primer cliente: pago o design partner

**Fecha:** 2026-08-06 · **Estado:** nueva

**Contexto.** La aritmética del embudo dice que 81 prospectos rinden entre 0 y 1 diagnósticos pagados, contra un gate que pedía 3 (`01-revision-plan.md` H1).

**Decisión.** Mantener la vía del diagnóstico pagado como preferida y habilitar, **para una sola clínica**, una vía de design partner: diagnóstico sin costo a cambio de cuatro semanas de colaboración con interlocutor asignado, métricas publicables, y piloto de bot pagado con descuento máximo de 20%.

**Alternativas descartadas.** Bajar el precio del diagnóstico a todos (destruye el ancla de precio para siempre); esperar a que la vía A funcione en frío (probablemente choca contra el gate del día 60 sin caso de éxito); regalar también el piloto (regala el producto, no compra prueba social).

**Consecuencia.** Se usa una vez. Si alguien está dispuesto a pagar, no se usa. El objetivo explícito es manufacturar el caso de éxito que hace funcionar la vía A del prospecto 20 al 80.

---

## D-007 · Número nuevo paralelo como patrón por defecto

**Fecha:** 2026-08-06 · **Estado:** nueva

**Contexto.** El WhatsApp de la clínica suele ser el teléfono personal de la recepcionista. Migrarlo a la API lo saca de la app normal (`01-revision-plan.md` H4).

**Decisión.** En v1 el bot toma un **número nuevo**, que se publica en web, Instagram y Google Business. El número histórico queda intacto en el teléfono de siempre. La migración del número existente es opción avanzada, solo si el cliente la pide y entiende la consecuencia.

**Alternativas descartadas.** Migrar siempre (rompe la operación diaria y crea un opositor interno el día 1); no ofrecer bot a quien no puede migrar (deja fuera a la mayor parte del mercado objetivo).

**Consecuencia.** Arranque inmediato sin trámite de portabilidad ni verificación de la empresa cliente en la ruta crítica. Contrapartida: el número nuevo parte sin historial de tráfico y hay que empujarlo desde todos los puntos de contacto.

---

## D-008 · Presupuesto de quema de lista: 30 por versión de mensaje

**Fecha:** 2026-08-06 · **Estado:** nueva

**Decisión.** Ninguna versión de mensaje de outreach se envía a más de 30 prospectos sin medir la tasa de respuesta. Bajo 15%, se reescribe antes de continuar.

**Razón.** Con ~120 clínicas en la geo, la lista es un recurso agotable. Sin este límite no se puede distinguir "mercado malo" de "mensaje malo", y no quedan clínicas para probar el mensaje corregido.

**Consecuencia.** Cada versión de mensaje se versiona y se registra quién recibió cuál, en `pipeline/funnel.csv`.

---

## D-009 · El plazo del SOW arranca con Meta verificado

**Fecha:** 2026-08-06 · **Estado:** nueva

**Contexto.** El SOW prometía 10-15 días hábiles post-pago, con la verificación de Meta Business en la ruta crítica y fuera de tu control (`01-revision-plan.md` H3).

**Decisión.** El plazo corre desde que la clínica entrega accesos **y** su Meta Business está verificado. Si la verificación se atrasa, se arranca por la ruta de número nuevo paralelo (D-007).

**Consecuencia.** Elimina un pasivo sin techo debajo de una firma. Exige explicar el prerrequisito en el kickoff, no en el día 12.

---

## D-010 · Arquitectura multi-tenant desde el cliente 1

**Fecha:** 2026-08-06 · **Estado:** nueva

**Contexto.** El gate del día 90 pide 5 clientes; la carga real con 3 setups concurrentes se va a ~160 horas al mes para una persona sola (`01-revision-plan.md` H7).

**Decisión.** Un solo workspace de n8n con flujos parametrizados. Una clínica nueva es un **archivo de configuración** (base de conocimiento, horarios, precios permitidos, número de handoff, credenciales), no una construcción nueva.

**Alternativas descartadas.** Una instancia por cliente (aísla mejor pero multiplica el mantenimiento por N y hace imposible el gate de 5); refactorizar en el cliente 3 (implica reescribir tres implementaciones vivas).

**Consecuencia.** Alrededor de 20% de esfuerzo extra en el cliente 1, a cambio de que el gate del día 90 sea alcanzable. Es la decisión técnica de mayor apalancamiento del plan.

---

## D-011 · La métrica contractual es "citas agendadas por el bot"

**Fecha:** 2026-08-06 · **Estado:** nueva

**Contexto.** La promesa se medía con un antes y después que requiere exportar chats de WhatsApp, cosa que ninguna clínica va a hacer (`01-revision-plan.md` H8).

**Decisión.** Lo que renueva el retainer son las **citas agendadas por el bot**, número que el propio bot produce y se reporta semanalmente. La línea base pasa a ser un conteo simple de 7 días que la recepcionista sí puede hacer, y es contexto, no la métrica del contrato.

**Consecuencia.** El dashboard semanal deja de ser un extra y pasa a ser el entregable que sostiene la renovación. Si el dashboard no se entrega, no hay argumento de renovación.

---

## D-012 · Probar el gancho de cumplimiento en el mismo batch

**Fecha:** 2026-08-06 · **Estado:** nueva, a validar

**Contexto.** La Ley 21.719 entra en vigencia el 1 de diciembre de 2026. Vender un bot es vender un deseo; vender cumplimiento es vender una fecha (`01-revision-plan.md` H9).

**Decisión.** A/B de mensaje en el mismo batch de outreach: gancho A "pierdes pacientes de noche" contra gancho B "el 1 de diciembre cambia el piso de datos personales y tu WhatsApp está dentro". Decide la tasa de respuesta medida.

**Restricción.** No se vende la línea AK1 sin abogado partner. El A/B mide el interés del gancho, no habilita la venta.

**Consecuencia.** Cuesta cero y no rompe la regla de vertical único. Si el gancho B gana con claridad, se reordena la secuencia comercial y se escribe una decisión nueva.

---

## D-013 · Repo propio para la ejecución, separado del archivo de investigación

**Fecha:** 2026-08-06 · **Estado:** nueva

**Decisión.** La ejecución vive en `C:\dev\GitHub\02-products\responde`, con git. `ideas-creativas-negocios` se conserva como archivo de la investigación y de cómo se tomó la decisión, sin borrar nada.

**Razón.** Un repo de decisión y un repo de operación tienen ritmos distintos. El de ideas casi no cambia; el de ejecución cambia cada semana con el pipeline. Mezclarlos hace que el historial de git no sirva para ninguno de los dos.

**Consecuencia.** `a1-agencia-ia/` queda congelado como snapshot histórico. Todo cambio operativo va en este repo. No se edita en dos lugares.
