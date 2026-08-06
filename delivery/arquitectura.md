# Arquitectura bot P1

Objetivo: cotizar e implementar en **10-15 días hábiles** desde accesos y verificación, sin rediseñar.
Stack default: **n8n (o Make) + WhatsApp Cloud API (Meta) + LLM + Google Calendar**.

---

## 1. Diagrama lógico

```
Paciente WA
    |
Meta Cloud API  ->  Webhook n8n
    |
[0] Resolver tenant por phone_number_id  ->  cargar config de la clinica
    |
[1] Normalizar mensaje (texto / audio a texto opcional)
    |
[2] Cargar sesion (Redis / Data Store / Supabase): estado + datos del lead
    |
[3] Router
      |- urgencia por keywords    -> plantilla URG + handoff
      |- opt-out / privacidad     -> flag + aviso admin
      |- handoff humano pedido    -> notify admin
      |- default                  -> LLM (system del playbook) + tools
    |
[4] Tools (function calling o nodos)
      . get_horarios()
      . get_slots(fecha)
      . create_precita / create_event
      . notify_human(payload)
    |
[5] Guardrails post-LLM (regex RUT, denylist medica)
    |
[6] Responder WA + log (sin datos de mas)
```

El paso `[0]` es la diferencia entre un bot y una plataforma. Ver §9.

---

## 2. Componentes

| Capa | Opción A (barata) | Opción B (más sólida) |
|------|-------------------|------------------------|
| Orquestación | n8n cloud o VPS | n8n en VPS con backups |
| Canal | WhatsApp Cloud API (oficial) | BSP (360dialog u otro) si la verificación se atrasa |
| LLM | modelo económico de clase mini/haiku | más fallback de modelo |
| Estado | n8n static data / Supabase | Postgres |
| Agenda | Google Calendar | Calendar más planilla puente |
| Secretos | credenciales de n8n | más gestor externo |
| Observabilidad | log en planilla más alerta por WA | más Sentry |

**No usar** cuentas de WhatsApp no oficiales ni scrapers. El riesgo de ban se paga con la reputación de la clínica, que es lo único que no se puede reponer.

---

## 3. Modelo de sesión (mínimo)

```json
{
  "tenant_id": "clinica-slug",
  "wa_id": "569...",
  "estado": "motivo|nuevo|horario|confirmacion|handoff",
  "nombre": null,
  "motivo": null,
  "nuevo": null,
  "pref_horario": null,
  "slot": null,
  "opt_out": false,
  "updated_at": "ISO"
}
```

TTL de sesión activa: 48 h sin mensajes, luego reset suave con saludo corto.

---

## 4. Costos variables

**Sin cuantificar. Es deuda bloqueante antes del primer contrato** (`docs/03-riesgos.md` R3).

| Ítem | Qué hay que medir |
|------|-------------------|
| Meta, conversaciones de servicio | las inicia el paciente; verificar el pricing vigente para Chile |
| Meta, plantillas de utilidad | **los recordatorios de cita entran acá y son la parte facturable** |
| LLM | tokens por turno reales, medidos en el demo |
| n8n | plan cloud o VPS |
| Dominio y webhook | HTTPS obligatorio |

El tope de conversaciones del retainer se define **con estos números medidos**, no con una cifra redonda. El demo del sandbox existe en parte para producirlos.

---

## 5. Plan de implementación (días hábiles)

Prerrequisito: Opción A de número (nuevo) o Meta Business verificado si es Opción B.

| Día | Hito |
|-----|------|
| 1-2 | Número, webhook, eco de "hola" |
| 3-4 | Config del tenant, sesión, router de urgencia y handoff |
| 5-7 | LLM más playbook personalizado más Calendar |
| 8-9 | Evals en staging |
| 10 | Soft launch, solo fuera de horario o 50% del tráfico |
| 11-12 | Ajustes más 1 h de capacitación a recepción |
| 13-15 | Buffer más dashboard semanal v0 |

---

## 6. Criterios de done P1

- [ ] 100% de los mensajes reciben respuesta en menos de 1 min (bot o error controlado)
- [ ] Casos P0 de las evals en verde, sin excepción
- [ ] El handoff llega al celular de administración
- [ ] Se crea la pre-cita o el evento de Calendar
- [ ] El opt-out funciona
- [ ] Log revisable por la clínica, sin PII innecesaria
- [ ] Dashboard semanal generándose

---

## 7. Riesgos y mitigación

| Riesgo | Mitigación |
|--------|------------|
| Ban o baja calidad de la cuenta WA | pacing, opt-in, plantillas aprobadas |
| Alucinación de precios | KB cerrada, prohibición en el system, filtro posterior |
| Clínica sin API de su software dental | Calendar o planilla en v1, siempre |
| Verificación de Meta atrasada | arrancar por número nuevo (§10) |
| Dependencia 24/7 del proveedor | SLA de 24 h hábiles por escrito, degradación con handoff |

---

## 8. Regla de no construir antes de vender

No se implementa código de **producción de cliente** hasta diagnóstico pagado o piloto firmado.

**Excepción explícita:** el bot demo sandbox, con clínica ficticia y en número propio, no es producción de cliente y sí se construye antes (`docs/04-decisiones.md` D-005). Es la herramienta de venta y el banco de pruebas de las evals.

---

## 9. Multi-tenant desde el cliente 1

Decisión D-010. Es la decisión técnica de mayor apalancamiento del plan: sin ella, el gate de 5 clientes al día 90 es aritméticamente imposible para una persona sola.

**Principio.** Un solo workspace de n8n con flujos parametrizados. **Una clínica nueva es un archivo de configuración, no una construcción nueva.**

**Config por clínica** (un archivo, versionado, sin secretos):

```json
{
  "tenant_id": "clinica-demo-elqui",
  "nombre": "Clínica Demo Elqui",
  "comuna": "Coquimbo",
  "direccion": "...",
  "horario": "Lun-Vie 9:00-19:00; Sab 9:00-13:00",
  "wa_phone_number_id": "...",
  "handoff_wa": "...",
  "urgencia_msg": "...",
  "precios_permitidos": { "control": "desde $..." },
  "calendar_id": "...",
  "kb_path": "tenants/clinica-demo-elqui/kb.md",
  "features": { "recordatorios": true, "cobranza": false }
}
```

**Reglas que lo mantienen sano:**

1. **Ningún `if` por nombre de clínica en los flujos.** Toda variación se expresa en config o en la KB. La primera vez que aparezca un `if cliente == X` el diseño ya se rompió.
2. El tenant se resuelve por `phone_number_id` entrante, en el paso `[0]`. Nunca se hardcodea.
3. Los secretos viven en credenciales de n8n, referenciados por nombre desde la config. **Nunca dentro del archivo de config.**
4. El playbook de prompts es una plantilla con variables. Personalizar es llenar variables y KB, no bifurcar el prompt.
5. Los logs se particionan por `tenant_id`. Una clínica jamás ve datos de otra, y eso hay que poder demostrarlo si lo preguntan.

**Costo.** Alrededor de 20% de esfuerzo extra en el cliente 1. **Beneficio.** El cliente 3 en adelante es configuración más QA, no desarrollo. Es exactamente lo que el gate del día 90 requiere y lo que el plan original daba por supuesto sin mecanismo.

**Señal de que se rompió:** si el setup del cliente 3 se siente como obra nueva, la plataforma no es multi-tenant y hay que bajar el gate a 3 clientes en vez de degradar la entrega.

---

## 10. Patrón de número: nuevo por defecto

Decisión D-007, riesgo R2.

| | Opción A - número nuevo (default) | Opción B - migrar el existente |
|---|---|---|
| Impacto en la clínica | ninguno, el teléfono de siempre sigue igual | el número deja de abrirse en la app normal de WhatsApp |
| Dependencia de verificación de Meta de la clínica | no | sí, y está en la ruta crítica |
| Historial de conversaciones | parte de cero | conserva el histórico |
| Tiempo de arranque | inmediato | sujeto a verificación |
| Cuándo usarla | siempre en v1 | solo si el cliente lo pide y entiende la consecuencia |

**Puesta en marcha de la Opción A:** publicar el número nuevo en el sitio, Instagram, Google Business y la firma de correo; agregar botón de WhatsApp en la web; mantener el número antiguo como está. Si a las 4 semanas el volumen del número nuevo es bueno, la migración deja de ser necesaria.
