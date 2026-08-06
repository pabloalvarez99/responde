# Cobro del diagnóstico ($99.000)

Sin pasarela el día 1. Orden de preferencia abajo.

> **Dónde van los datos de cuenta.** Ni en este repo, ni en el vault `C:\obsidian-mind`, ni en Notion. El vault se espeja a Notion y lo leen varios agentes.
> Copia única recomendada: **gestor de contraseñas**, o archivo local en `C:\dev\GitHub\02-products\responde\local\pago.md` (la carpeta `local/` está en `.gitignore`).

SOW listo: `sow-diagnostico.md`.

---

## Opción A - Transferencia (lo más simple en Chile)

1. Cuenta personal o de empresa, si ya existe.
2. Mensaje al cliente, rellenando desde la nota local:

```
Datos para el diagnóstico express ($99.000):

Banco: [banco]
Tipo: [cuenta vista/corriente]
Número: [****]
Nombre: [titular]
RUT: [rut]
Email para comprobante: [email]

Al pagar, responde "acepto el diagnóstico Responde" (alcance en el SOW).
Al recibir el comprobante agendamos kickoff de 15 min
y coordinamos la revisión del WhatsApp (sin fichas clínicas).
```

3. Guardar el comprobante en `local/clientes/[clinica]/comprobantes/`, fuera de git.

### Checklist de una sola vez (capitán, 20 min)

- [ ] Crear la nota local con banco, RUT y correo reales
- [ ] Probar que el mensaje se ve bien pegado en WhatsApp
- [ ] Decidir boleta de honorarios sí o no para el primer $99.000
- [ ] **Verificar la tasa de retención de honorarios vigente 2026** y decidir si el precio publicado es bruto o neto. Con retención, $99.000 facturados no son $99.000 recibidos.
- [ ] (Opcional) Link de Flow o Mercado Pago por monto fijo, y pegarlo como Opción B activa

## Opción B - Flow / Mercado Pago

- Link de pago de monto fijo $99.000.
- Se pega en el one-pager y en la respuesta post-entrevista.
- Ventaja: menos fricción. Desventaja: comisión.

## Opción C - Design partner (una sola vez)

No es "gratis": es un intercambio con contrapartidas escritas. Ver `docs/04-decisiones.md` D-006.

Solo para el primer piloto y solo si:

- Dolor score 4 o más y decisor claro
- Aceptan métricas publicables (antes y después, sin datos de pacientes)
- Compromiso escrito de 4 semanas de colaboración con interlocutor asignado
- **El bot no es gratis:** setup con descuento máximo de 20%, retainer a precio full

No se usa si hay alguien dispuesto a pagar el diagnóstico.

## Boleta o factura

- Persona natural: boleta de honorarios, o factura si ya hay giro.
- Sin formalizar todavía: para $99.000 muchos aceptan transferencia más comprobante. Cuando haya volumen, SpA y facturación.
- El plan es formalizar **después** del primer cliente, no antes.

## Checklist legal mínimo (sentido común, no abogado)

- [ ] No pedir fichas clínicas ni datos sensibles de pacientes; preferir agregados o capturas con nombres tapados
- [ ] Acuerdo de confidencialidad simple por WhatsApp o correo si la clínica lo pide
- [ ] El informe es de la clínica; no se publica sin permiso escrito
