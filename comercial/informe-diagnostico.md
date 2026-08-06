# Informe de diagnóstico express - Responde

**Clínica:** _[nombre]_  
**Comuna:** _[comuna]_  
**Contacto:** _[nombre, rol, WA]_  
**Fecha muestreo:** _[rango]_  
**Elaborado por:** _[tu nombre]_  
**Precio cobrado:** $99.000 CLP  
**Válido para descuento en setup hasta:** _[fecha +30 días]_

---

## 1. Resumen ejecutivo (5 líneas máx.)

- **Situación actual:** …
- **Fuga estimada:** ~_N_ oportunidades/semana fuera de horario o sin respuesta oportuna
- **Valor en juego:** si 1 de cada 4 fugas se convierte y el ticket de entrada es $_X_, hay ~$_Y_/mes en juego  
  _(Método: `comercial/calc-roi.md` - mostrar rangos, no un solo número heroico.)_
- **Recomendación:** Paquete 1 (Bot agenda WhatsApp) / Paquete 2 / Bundle / no-go
- **Inversión propuesta:** setup $… + $…/mes · SOW: `comercial/sow-p1-bot.md`

---

## 2. Cómo atienden hoy

| Dimensión | Hallazgo |
|-----------|----------|
| Quién responde | |
| Horario real de respuesta | |
| Herramientas (WA Business, plantillas, bot, Dentalink, Calendar…) | |
| Tiempo medio 1ª respuesta (horario) | |
| Tiempo medio 1ª respuesta (fuera de horario) | |
| % mensajes sin respuesta a 24h | |
| No-shows / confirmación de citas | |

### Flujo actual (texto o diagrama simple)

```
Paciente escribe → [¿quién?] → [¿cuándo?] → agenda / se pierde / handoff
```

---

## 3. Muestreo

- **Fuente:** export chat / revisión compartida pantalla / log de 7-14 días (anonimizado)
- **N mensajes revisados:** _
- **Criterio de “fuga”:** sin respuesta útil en &gt;X min en horario, o sin respuesta hasta el día siguiente fuera de horario, o paciente que dice “ya agendé en otro lado”

| Tipo de mensaje | Cantidad | % |
|-----------------|----------|---|
| FAQ (horario, dirección, precios) | | |
| Quiero agendar | | |
| Confirmar / mover cita | | |
| Urgencia / dolor | | |
| Cobranza / admin | | |
| Otro | | |

**Fugas contadas:** _N_ en _D_ días → **~_N/sem_**

---

## 4. Oportunidades priorizadas

### O1 - _título_ (impacto alto / esfuerzo bajo)
- Qué automatizar:
- Métrica de éxito:
- Estimación citas o horas recuperadas:

### O2 - …
### O3 - …

---

## 5. Propuesta de implementación

| Ítem | Alcance v1 | Fuera de alcance v1 |
|------|------------|---------------------|
| Respuesta FAQ | Lista aprobada por la clínica | Diagnósticos clínicos |
| Calificación lead | Motivo, horario, nuevo/antiguo | Ficha clínica completa |
| Agenda | Google Calendar / sheet puente | Integración profunda Dentalink (fase 2) |
| Recordatorios | 24h y 2h antes | Llamadas de voz |
| Handoff | Keyword o botón “hablar con persona” | |

**Precio:**  
- Setup: $990.000 (menos $99.000 diagnóstico = **$891.000**)  
- Retainer: $199.000/mes  
- Plazo: 10-15 días hábiles post-accesos  
- Métrica acordada semana 4: _[ej. 100% respuesta &lt;1 min; ≥N citas/mes vía bot]_

---

## 6. Riesgos y requisitos del cliente

- [ ] Número WhatsApp Business y acceso al proveedor API
- [ ] Lista de FAQs y precios orientativos firmada
- [ ] Calendario de disponibilidad real
- [ ] Protocolo de urgencias (siempre humano / derivación SES)
- [ ] Responsable interno 1h/semana las primeras 2 semanas

---

## 7. Próximos pasos

1. Aprobación de esta propuesta por escrito (mail/WA).  
2. 50% setup para agendar kickoff.  
3. Kickoff + accesos.  
4. Go-live + reporte semanal 4 semanas.

---

## Anexo - Notas crudas de entrevista

_(pegar bullets del CSV / call)_
