# Estructura carpeta cliente (local, no git público)

```
clientes/
  clinica-slug/
    00-ficha.md          # nombre, WA, dolor, scores, precios pactados
    01-comprobantes/     # PDF transferencias
    02-accesos.md        # qué tienen / qué falta (sin passwords en claro si es posible)
    03-playbook.md       # system personalizado (fork de delivery/playbook-prompts.md)
    04-evals/            # corridas 12
    05-informes/         # diagnóstico 06
    06-logs/             # exports semanales
    07-dashboard.csv     # copia de pipeline/dashboard-semanal.csv
    08-permisos-caso.md  # OK publicación
```

## 00-ficha.md plantilla

```markdown
# [Clínica]
- Comuna:
- Contacto / rol / WA:
- Estado pipeline:
- Dolor score:
- Ticket 1ª cita approx:
- Msgs/día approx:
- Agenda tool:
- Paquete: diag | P1 | bundle
- Setup $ / retainer $:
- Go-live target:
- Notas:
```
