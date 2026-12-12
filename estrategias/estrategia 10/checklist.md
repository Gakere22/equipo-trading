# Estrategias de scalping · 10 · Checklist

## Soporte 15M + cuña 5M + estructura 1M (US100): checklist de una página

Versión del 11/12/2026. Testeada en backtest (5 años de Exness, en muestra), no validada. Vigente: se opera en demo desde el 11/12/2026 (reemplaza a la v1). Compra; la venta es el espejo (resistencia, cuña ascendente, máximo más bajo en 1M). Pivotes de 3 velas a cada lado en 15M, 5M y 1M. Velas cerradas.

Reglas completas: [README.md](README.md).

### 1 · Soporte y primer impulso (15M)

- [ ] A es un mínimo de pivote de 15M a 0,5 ATR(15M) o menos de un mínimo de pivote anterior (de 3 h a 5 días antes)
- [ ] B es el primer máximo de pivote de 15M después de A, sin mínimos más bajos que A en el medio
- [ ] B − A ≥ 1,5 ATR(15M) · B confirmado (pasaron 3 velas de 15M = 45 minutos)

### 2 · Retroceso en zona

- [ ] El precio llegó al 38,2% = B − 0,382 × (B − A)
- [ ] Nunca perforó el 61,8% = B − 0,618 × (B − A) y no superó B

### 3 · Cuña descendente y ruptura (5M)

- [ ] Desde B: dos máximos de pivote que bajan y dos mínimos de pivote que bajan
- [ ] La línea de máximos cae más rápido que la de mínimos (se juntan; si son paralelas es un canal: no vale)
- [ ] Vela alcista que cierra arriba de la línea de máximos; la anterior cerraba debajo · dentro de 4 h desde que se confirmó B

### 4 · Estructura (1M) y entrada

- [ ] Mínimo de pivote de 1M más alto que el mínimo del retroceso
- [ ] Vela de 1M que cierra arriba del máximo hecho entre la ruptura y ese mínimo · dentro de 60 minutos
- [ ] Si el precio perfora el mínimo del retroceso: se cancela
- [ ] Entrada a mercado en la apertura de la vela de 1M siguiente

### 5 · Niveles

| Nivel | Cuenta | Ejemplo 18/11/2026 (A 26.869,90 · B 27.269,64) |
|---|---|---|
| Zona | 38,2% y 61,8% del impulso | 27.116,94 a 27.022,60 |
| Stop | B − 0,786 × (B − A) − 3 | 26.952,44 |
| Objetivo | Entrada + 2 × (entrada − stop) | Entrada 27.127,64 → 27.478,03 |
| Lote (USD 10) | 10 / (entrada − stop) | 10 / 175,2 = 0,057 → 0,05 |

### 6 · Al anotarla en la planilla

- [ ] ID (fecha-número), hora, compra o venta, A, B, mínimo del retroceso, entrada, stop, objetivo
- [ ] Resultado en R (2, −1) y cuánto tardó · capturas de 15M, 5M y 1M con el ID
- [ ] Meta: 30 casos nuevos desde el 11/12/2026 para comparar con el backtest

### Backtest (Exness USTECm, oct 2021 - dic 2026, spread incluido, en muestra)

Compras 123 operaciones, 39,8% ganadoras, factor 1,32 sin costos / 1,21 con spread. Ventas 124, 45,2%, 1,65 / 1,51. Total 247, 42,5%, 1,48 / 1,35, +0,22R por operación. 2021-2023: 0,94; 2024-2026: 1,68. Duración mediana 7 horas; solo 13 entradas entre 11:00 y 14:00.

### Cuándo no

Sin soporte medible · impulso que no es el primero o menor a 1,5 ATR · retroceso que no llegó al 38,2% o pasó el 61,8% · líneas paralelas · ruptura sin estructura en 1M · más de 4 h desde B o más de 60 min desde la ruptura · 15 minutos antes o después de datos importantes (ver agente de Noticias).

---

*Estrategias de scalping · Checklist estrategia 10 · Plan de capacitación v2. Convertido a Markdown desde "10 Soporte 15M, cuña 5M y estructura 1M - checklist de una página.pdf" (11/12/2026) sin cambios en las reglas.*
