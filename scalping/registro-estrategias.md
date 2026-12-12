# Registro de estrategias de Scalping

Estrategias que diseña el agente de Scalping (skill `trading-scalping`). Cada estrategia se registra copiando la plantilla de abajo, que es el formato del skill. No se borran: si una cambia, se agrega una versión nueva (v1.1, v1.2...) y la anterior pasa a descartada. Un solo cambio por versión, así se sabe qué causó la diferencia.

**Estados posibles:** idea, en backtest, en replay, en demo, descartada.

Hasta los meses 7 y 8 del plan (prueba de scalping en 1 minuto), ninguna estrategia pasa a demo: todo va a backtest y replay.

---

## Plantilla

```markdown
## S-<número> · <nombre corto> · v1.0

- **ID:** S-<número> · **Versión:** v1.0 · **Activo:** US100 · **Estado:** idea / en backtest / en replay / en demo / descartada
- **Fecha:** AAAA-MM-DD
- **Hipótesis:** por qué debería funcionar.
- **Horario:** ventana en hora argentina.
- **Marcos temporales:** contexto / setup / gatillo.
- **Contexto:** condición medible para operar o no operar.
- **Setup:** condiciones medibles (sí/no).
  1. [ ] 
  2. [ ] 
  3. [ ] 
- **Gatillo de entrada:** exacto.
- **Stop:** dónde y por qué, en puntos.
- **Objetivo y gestión:** R esperado, parciales, break-even (reglas fijas).
- **Invalidación:** qué anula el setup antes de entrar.
- **Costos:** spread típico en ese horario y % del stop (más de 10%: aviso; más de 20%: se descarta o se agranda el marco temporal).
- **Muestra mínima:** operaciones antes de concluir (nunca menos de 30).
- **Métrica de éxito:** expectativa en R, tasa de acierto, máximo drawdown en R.
- **Cómo sabríamos que no funciona:** criterio concreto de descarte.

Siempre excluye las ventanas de no operar del agente de Noticias y respeta los topes del agente de Riesgo y capital.

### Historial de cambios
- AAAA-MM-DD · v1.0: <qué cambió y por qué>.
```

---

## Estrategias registradas

## S-1 · Soporte 15M + cuña 5M + estructura 1M · v1.0

- **ID:** S-1 · **Versión:** v1.0 · **Activo:** US100 (USTECm en Exness) · **Estado:** en demo (backtest en muestra, sin validar)
- **Fecha:** 2026-12-11
- **Reglas completas:** [estrategias/estrategia 10/README.md](../estrategias/estrategia%2010/README.md) · **Checklist:** [estrategias/estrategia 10/checklist.md](../estrategias/estrategia%2010/checklist.md). Es la estrategia 10, vigente según [estrategias/VIGENTE.md](../estrategias/VIGENTE.md).
- **Hipótesis:** después de un rebote fuerte en un soporte de 15M, un retroceso sano se frena entre el 38,2% y el 61,8% del impulso dibujando una cuña en 5M. Si la cuña se rompe a favor y en 1M aparece estructura (mínimo más alto y cierre sobre el máximo previo), los vendedores se quedaron sin fuerza y el impulso sigue.
- **Horario:** sin ventana fija definida. En el backtest la mayoría de las entradas fueron fuera de 11:00 a 14:00 (solo 13 en 5 años) y la operación mediana duró 7 horas.
- **Marcos temporales:** contexto 15M / setup 5M / gatillo 1M.
- **Contexto:** mínimo A de pivote en 15M a 0,5 ATR(15M) o menos de un mínimo de pivote anterior (de 3 h a 5 días antes). Primer impulso A→B ≥ 1,5 ATR(15M).
- **Setup:**
  1. [ ] Retroceso que llega al 38,2% del impulso sin perforar el 61,8% ni superar B.
  2. [ ] Cuña descendente en 5M desde B (máximos y mínimos que bajan y convergen).
  3. [ ] Vela alcista de 5M que cierra sobre la línea de máximos, dentro de 4 h desde que se confirmó B.
- **Gatillo de entrada:** en 1M, mínimo de pivote más alto que el mínimo del retroceso y cierre sobre el máximo hecho entre la ruptura y ese mínimo (máximo 60 minutos). Entrada a mercado en la apertura de la vela de 1M siguiente.
- **Stop:** B − 0,786 × (B − A) − 3 puntos. Va detrás del 78,6% del impulso para dejarle lugar al retroceso.
- **Objetivo y gestión:** 2R fijo, sin parciales ni break-even. Una entrada por impulso.
- **Invalidación:** el retroceso perfora el 61,8% o supera B; las líneas de la cuña son paralelas; pasan más de 4 h desde B o más de 60 minutos desde la ruptura; el precio perfora el mínimo del retroceso.
- **Costos:** el backtest descuenta el spread de MT5 de cada vela de entrada. El % del stop en demo está pendiente de medir.
- **Muestra mínima:** 30 operaciones nuevas desde el 11/12/2026.
- **Métrica de éxito:** factor de ganancia con costos ≥ 1,3 (backtest en muestra: 1,35, +0,22R por operación, 42,5% ganadoras, caída máxima 24,6R en 247 operaciones).
- **Cómo sabríamos que no funciona:** si con 30 operaciones nuevas el factor con costos da menos de 1,3, no se valida. El criterio de descarte definitivo lo define el agente de Estrategias.

Venta: espejo (resistencia de 15M, cuña ascendente en 5M, máximo más bajo en 1M). Stop = B + 0,786 × (A − B) + 3.

### Historial de cambios
- 2026-12-11 · v1.0: Se registra la estrategia 10 como S-1. Pasa a ser la estrategia vigente y se opera en demo. Backtest en muestra, sin validar fuera de muestra.
