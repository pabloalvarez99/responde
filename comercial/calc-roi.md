# Calculadora ROI - diagnóstico / bot (mental + hoja)

Usar en entrevista o en el informe § valor en juego.

## Inputs

| Variable | Símbolo | Ejemplo |
|----------|---------|---------|
| Msgs nuevos con intención de cita / semana (fuera de horario o sin resp. útil) | M | 20 |
| % que se pierde hoy por demora (juicio clínico del dueño) | P | 25% → 0.25 |
| % de esos que el bot recuperaría (conservador) | R | 40% → 0.40 |
| Ticket medio 1ª visita / plan de entrada (CLP) | T | 80_000 |
| Margen contribución aprox. (opcional) | G | 0.5 |

## Fórmulas

```
Fugas/semana     ≈ M × P
Recuperables/sem ≈ Fugas × R
Citas/mes        ≈ Recuperables × 4.3
Ingreso/mes      ≈ Citas/mes × T
(Con margen)     ≈ Ingreso/mes × G
```

### Ejemplo numérico

```
M=20, P=0.25 → 5 fugas/sem
R=0.40 → 2 recuperables/sem → ~8.6 citas/mes
T=80_000 → ~$688.000/mes brutos en juego
Setup 990k se paga solo en ~1.5 meses de ese margen grueso
Retainer 199k << 1 cita recuperada/mes si T alto
```

## Cómo preguntar sin sonar vendedor

1. “¿Cuántos msgs de gente nueva les llegan de noche/finde en una semana?”  
2. “Si tuvieras que poner un % que se va por demora, ¿más cerca de 10, 25 o 50?”  
3. “¿Cuánto deja más o menos una primera evaluación o limpieza?”  

Luego enseñas la cuenta en voz alta (transparencia).

## Regla de honestidad

- Usa **rangos** en el informe (“entre X e Y”).  
- No prometas el escenario optimista en el contrato.  
- Si M es bajo (&lt;5/sem), el bot puede no pagar → dilo y vende solo playbook/taller o no vendas.
