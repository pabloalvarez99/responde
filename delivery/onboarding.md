# Onboarding Paquete 1 - Bot WhatsApp

Usar el día en que paguen setup (o 50% + hito).  
Arquitectura: `delivery/arquitectura.md`. Playbook: `delivery/playbook-prompts.md`. Evals: `delivery/evals.md`.

---

## T−1 (antes del kickoff)

- [ ] Pago setup confirmado / comprobante en `clientes/[slug]/`  
- [ ] SOW o mensaje de aceptación alcance P1 (precio, retainer, qué incluye)  
- [ ] Contacto admin + dueño (WA)  
- [ ] Crear carpeta cliente: `accesos.md`, `comprobantes/`, `evals/`, `logs/`

## Día 0 - Kickoff 45 min

- [ ] Quién responde hoy; horarios; urgencias  
- [ ] Ticket medio 1ª cita; especialidades; tono  
- [ ] Agenda: Google Calendar vs otro  
- [ ] Número WA destino (Business) y si ya tiene WABA  
- [ ] Keywords urgencia locales  
- [ ] Precios referenciales permitidos en bot  
- [ ] Handoff: a qué número y en qué casos  
- [ ] Firma/OK de textos legales light (privacidad en bio WA)

## Días 1-2 - Canal

- [ ] Meta Business / WABA  
- [ ] Webhook n8n ecos  
- [ ] Plantilla opcional “fuera de horario” si aplica  
- [ ] Número de prueba interno

## Días 3-7 - Cerebro

- [ ] Personalizar system `delivery/playbook-prompts.md` con variables clínica  
- [ ] KB horarios/dir/pagos  
- [ ] Sesiones + estados  
- [ ] Router urgencia / handoff / opt-out  
- [ ] Calendar create pre-cita  
- [ ] Notify admin (WA o email)

## Días 8-9 - QA

- [ ] Correr evals P0 + P1 (`delivery/evals.md`)  
- [ ] Corregir fallos  
- [ ] Recepción prueba 30 min con guion

## Días 10-12 - Soft launch

- [ ] Solo fuera de horario **o** 50% del tráfico  
- [ ] Dueño/admin monitorea 3 días  
- [ ] Log diario: msgs, handoffs, pre-citas  
- [ ] Ajustes playbook

## Día 13-15 - Handover

- [ ] Training 1h recepción  
- [ ] Dashboard semanal v0 (Sheet)  
- [ ] Retainer: fecha cobro mes 1  
- [ ] Encuesta 3 preguntas NPS interno  
- [ ] Pedir permiso para caso de éxito (plantilla `comercial/caso-exito-template.md`)

---

## Accesos que debes pedir (checklist WA al cliente)

```
Para el setup necesito:
1) Admin del Facebook/Meta Business de la clínica (o crear uno)
2) Número de WhatsApp Business que usarán
3) Correo Google de la agenda (o invitar mi servicio al Calendar)
4) Lista: horarios, dirección, precios referenciales OK, texto de urgencia
5) Celular de handoff 24/7 del responsable
```

## Definición de done (cobrar hito final si aplica)

Ver `delivery/arquitectura.md` §6. Sin P0 en rojo no se llama “en producción”.
