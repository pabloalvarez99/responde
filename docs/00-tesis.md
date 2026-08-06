# 00 - Tesis: Responde

**Qué es.** Una agencia de implementación que instala agentes de IA sobre WhatsApp para clínicas dentales, de modo que ningún paciente que escribe quede sin respuesta. Primero Coquimbo y La Serena, después el norte chico.

**Nombre de trabajo.** Responde. Sin marca registrada ni SpA hasta el primer cliente a precio full.

---

## 1. De dónde sale

Es la idea **A1** del portafolio `ideas-creativas-negocios`: primera de 120 ideas evaluadas, con nota **4,45 / 5,00** en una matriz de seis criterios ponderados (fit con capacidades propias 25%, velocidad a primer ingreso 20%, tamaño de mercado 20%, inversión inicial 15%, defensibilidad 10%, escalabilidad regional 10%).

Ganó por una razón simple: es la única del top que **cobra en semanas** sin depender de construir producto, y el core lo puede operar una persona sola.

El archivo de investigación completo (120 fichas, matriz, contexto Chile 2026) se queda en `ideas-creativas-negocios`. Este repo es solo la ejecución de la ganadora.

---

## 2. El problema, en concreto

El paciente escribe a las 21:40. Nadie contesta hasta mañana. Para entonces ya agendó en la clínica de al lado.

Tres hechos que lo sostienen:

1. En la pyme chilena **WhatsApp es la recepción real**, no un canal secundario. Es donde se pregunta precio, se pide hora y se cancela.
2. La recepcionista no puede estar 24/7. El lead sí llega 24/7. La fuga se concentra en noche, almuerzo y fin de semana, que es justo cuando el paciente con dolor decide.
3. En dental el valor de recuperar **una sola cita** supera varios meses de retainer. Un tratamiento medio va de $80.000 a más de $2.000.000. La aritmética del ROI no requiere que el cliente crea en IA, solo que sepa cuánto vale un paciente.

## 3. Por qué dental y no "pymes en general"

"Pymes" no es un mercado. Dental cumple cuatro condiciones simultáneas que casi ningún otro vertical junta:

| Condición | Dental |
|---|---|
| Ya operan por WhatsApp | canal principal de agenda y confirmación |
| Ticket alto | una cita recuperada paga meses de servicio |
| Dolor medible sin auditoría | mensajes sin responder se cuentan en el teléfono |
| Delivery liviano | bot + calendario, sin integrar sistemas propietarios en v1 |
| Nicho acotado y gremial | 3.000-5.000 clínicas en Chile, se vende de boca en boca |

**Por qué no inmobiliarias primero**, aunque hay sinergia con ChileArrienda: el ciclo del lead inmobiliario es más largo y ruidoso, y el ROI del bot tarda más en demostrarse. En dental, una hora agendada a medianoche es prueba social inmediata.

**Pivot de vertical si falla el gate:** centros de estética o barberías premium. Mismo patrón de WhatsApp más agenda, ticket medio alto.

## 4. Por qué Coquimbo y La Serena

No es un mercado más chico por accidente, es una ventaja elegida:

- Menos ruido que Santiago y boca a boca gremial más rápido.
- Se puede **visitar la clínica**. La confianza sube frente a un proveedor 100% remoto, y en un servicio de confianza eso es el factor de cierre. Esto hay que convertirlo en táctica, no dejarlo como argumento (ver `01-revision-plan.md` H1).
- Competencia de "agencia IA dental" prácticamente nula en la región.

Contrapartida honesta: el estanque es chico, del orden de 120 clínicas reales. Es un **recurso agotable** y se administra como tal, con presupuesto de quema por versión de mensaje.

## 5. La oferta

| Paso | Producto | Precio |
|---|---|---|
| Cuña | Diagnóstico express, 5-7 días, informe + 30 min | **$99.000** (se descuenta del setup si avanzan en 30 días) |
| Core | **P1** Bot de atención y agenda WhatsApp | **$990.000** setup + **$199.000**/mes |
| Complemento | **P2** Automatización de back-office | $690.000 + $149.000/mes |
| Alternativa de entrada | Taller in-clinic (hasta 6 personas, 3 h) | $190.000 |

Upsells, solo después del core: **AH2** línea de voz ($590k + $149k/mes) y **AK1** pack de protección de datos ($390k-$750k).

Detalle en `comercial/oferta.md`. Precios en CLP más IVA.

## 6. Economía unitaria (estado: sin modelar, es deuda)

**Esto es un hueco conocido del plan, no un dato.** Ver `01-revision-plan.md` H6.

Lo que se sabe: el retainer es $199.000/mes con tope de 2.000 conversaciones. Lo que falta cuantificar antes de firmar el primer contrato:

- Precio vigente de Meta por categoría de mensaje. Las conversaciones que inicia el paciente y las plantillas de utilidad no cuestan lo mismo, y los recordatorios de cita son plantillas.
- Tokens de LLM por conversación, medidos en el demo, no estimados.
- Infraestructura: n8n, hosting, monitoreo.
- Horas propias reales, que en los meses 1 y 2 de cada cliente son 3-4× la hora contractual.

Plantilla de cálculo en `02-plan-90-dias.md` §Economía unitaria. Se llena con el demo del H2, antes del primer cliente.

## 7. Cómo se defiende esto

Es un negocio de servicios, así que el foso no es tecnológico. Las tres barreras reales, en orden de solidez:

1. **Especificidad del vertical.** El playbook dental con guardrails de urgencia médica, la batería de evals P0 y el manejo de "no inventes el precio de un implante" no se improvisan. Un competidor genérico con un chatbot de plantillas pierde en la primera demo.
2. **Prueba social local.** El primer caso de éxito documentado en la Cuarta Región abre las demás. En un gremio chico, dos referencias valen más que cualquier campaña.
3. **Costo de cambio operativo.** Una vez que la agenda y el flujo de urgencias pasan por el bot, cambiar de proveedor es una migración, no una decisión de compra.

Lo que **no** es foso: el stack. n8n, la API de Meta y un LLM los tiene cualquiera. Por eso el plan prohíbe competir por precio.

## 8. La secuencia larga

Responde no es el negocio final, es la primera línea de una oferta que el portafolio ya identificó: **"el departamento de tecnología externo de la pyme chilena"**.

```
Enseñar (taller) → Medir (diagnóstico) → Automatizar (P1 bot + AH2 voz)
                 → Reputar (reseñas) → Proteger (AK1 datos)
```

Mismo cliente, mismo canal de venta, líneas en secuencia y no en paralelo. La regla que lo mantiene sano: **no se toma una segunda línea de producto ni un segundo vertical antes de tener 5 clientes en el primero.**

## 9. Qué haría fallar esto

Los cinco riesgos ordenados por probabilidad de matar el negocio. Registro completo con mitigaciones en `03-riesgos.md`.

1. **No arrancar.** El riesgo real y actual: cinco días con el material listo y cero mensajes enviados.
2. **Que el dueño del WhatsApp sea la recepcionista** y migrar el número sea inviable. Se mitiga con el patrón de número paralelo.
3. **Que el margen del retainer no exista** y se descubra con tres clientes firmados al precio equivocado.
4. **Que no haya volumen suficiente** de mensajes en clínicas de 1-2 sillones para que el bot se pague. La calculadora de ROI ya obliga a decirlo y a no vender en ese caso.
5. **Commoditización.** Se mitiga con vertical único, no con precio.

## 10. Criterio de muerte

Está escrito para poder cumplirse sin discutir:

> Si al día 60 desde el primer mensaje enviado hay **cero pagos totales**, se detiene Responde dental. Se evalúa pivot a estética o se activa E3 (ChileArrienda) del portafolio.

Y el corolario: si hay diagnósticos pagados pero ningún P1 vendido, el problema es el precio del setup o la oferta, no el mercado. En ese caso se ajusta la oferta 30 días más antes de matar.
