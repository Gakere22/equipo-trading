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

## S-2 · Ruptura de la banda de ruido con tendencia en 5M · v1.0

- **ID:** S-2 · **Versión:** v1.0 · **Activo:** US100 (USTECm en Exness) · **Estado:** idea
- **Fecha:** 2026-12-12
- **Fuente:** PDF de un espectador del canal Algovibes, "The Strategy I Couldn't Break: NAS100 intraday trend following" (28/11/2026), mostrado en el video de Algovibes de diciembre 2026. Réplica independiente con datos de CFD NAS100: [github.com/Darthh/NasdaqBacktests](https://github.com/Darthh/NasdaqBacktests) (publicada del 7 al 10/12/2026). No leímos el PDF original: todo sale de la réplica.
- **Hipótesis:** el Nasdaq tiene días de tendencia intradía. Cuando el precio se aleja de la apertura de las 09:30 NY más de lo que se movió "normalmente" a esa misma hora en las últimas 14 sesiones, y además el movimiento es eficiente (poco zigzag), es más probable que siga que que vuelva. Se gana con pocas operaciones grandes (seguimiento con stop móvil), no con alta tasa de acierto.
- **Horario:** entradas de 09:40 a 15:00 hora de Nueva York = 11:40 a 17:00 ART (con horario de invierno de EE. UU.; desde marzo, 10:40 a 16:00 ART). Cierre forzado a las 15:55 NY = 17:55 ART. ⚠️ Choca con las reglas de gestión vigentes (entradas 11:45 a 13:45 ART, cierre por tiempo 15:45 ART): ver ambigüedades.
- **Marcos temporales:** contexto, setup y gatillo en 5M (el contexto de "ruido" usa la apertura diaria de las 09:30 NY).
- **Contexto:** se opera solo dentro del horario y fuera de las ventanas de no operar del agente de Noticias. Una posición por vez.
- **Setup (compra; venta es espejo), todo sobre una vela de 5M cerrada:**
  1. [ ] Cierre > EMA 16 y EMA 16 actual > EMA 16 de 3 velas antes.
  2. [ ] Cierre > máximo más alto de las 8 velas anteriores.
  3. [ ] ER20 > 0,40. ER20 = |cierre − cierre de hace 20 velas| ÷ suma de los 20 movimientos absolutos de cierre a cierre.
  4. [ ] Cierre > banda superior de ruido. m = promedio, en las 14 sesiones completas anteriores, de |cierre a esa misma hora ÷ apertura 09:30 − 1|. O = apertura 09:30 de hoy, P = cierre 16:00 NY de la sesión anterior. Banda superior = máx(O, P) × (1 + m); banda inferior = mín(O, P) × (1 − m).
- **Gatillo de entrada:** a mercado en la apertura de la vela siguiente a la vela de señal.
- **Stop:** inicial a 2 × ATR14 (5M) desde la entrada. Después, stop móvil a 3,5 × ATR14 detrás del mejor precio desde la entrada; se actualiza al cierre de cada vela de 5M y solo se acerca. En 2026 (USTECm, 09:40 a 15:00 NY) el ATR14 de 5M tuvo mediana 40 puntos (p25 28, p75 55): stop inicial típico de 56 a 110 puntos, mediana 80.
- **Objetivo y gestión:** sin objetivo fijo. Sale por stop móvil o por tiempo a las 15:55 NY. Sin parciales ni break-even. Después de cerrar, se rearma con una vela de 5M que cierre dentro de la banda, o al día siguiente.
- **Invalidación:** la señal no vale si la vela siguiente abre fuera del horario de entradas o dentro de una ventana de no operar; si ya hay una posición abierta; si no se rearmó desde la última operación.
- **Costos:** spread mediano de USTECm en 2026 (export MT5): 2,1 puntos de 09:40 a 10:30 NY y 1,9 puntos después. Con stop mediano de 80 puntos es 2 a 3% del stop: bien debajo del 10%. La réplica mide 3,4 puntos de spread en la primera hora con otro proveedor; con 2 a 3 puntos fijos todo el día el resultado casi no cambia.
- **Evidencia publicada (no propia):** réplica 2020-2025 con costos de spread: 846 operaciones, 36,3% ganadoras, ganancia media 1,85R, pérdida media 0,83R, +0,144R por operación, factor 1,27, caída máxima 18,2R. Con 1 punto de deslizamiento por lado: factor 1,20. 2026 hasta el 13/11: +26,2R, factor 1,45, caída máxima 23,3R; el autor aclara que parte de 2026 se vio antes de congelar las reglas, así que no es fuera de muestra limpio.
- **Muestra mínima:** backtest propio con datos de Exness 2021-2026 (más de 500 operaciones esperadas) y después 30 operaciones en replay.
- **Métrica de éxito:** en el backtest propio con spread de Exness: expectativa > +0,10R, factor ≥ 1,2, caída máxima ≤ 25R, y resultado positivo en el tramo fuera de muestra que defina el agente de Estrategias.
- **Cómo sabríamos que no funciona:** si con datos de Exness el factor con costos da menos de 1,1, o el tramo fuera de muestra da negativo, se descarta. También se descarta si, al recortarla a la ventana de Nahuel, la expectativa cae a cero o menos.

**Partes ambiguas o no probables tal como están:**
- No leímos el PDF original; solo la réplica. La propia réplica cita parámetros "originales" EMA 20 y 10 velas, distintos de EMA 16 y 8 velas de las reglas base, sin explicarlo.
- El marco del ATR14 no está dicho explícitamente; se asume 5M porque los filtros corren en 5M.
- La réplica no tiene tope de operaciones por día. Las reglas de riesgo del equipo (máximo 3 por día, 2 pérdidas seguidas terminan la sesión) cambian la secuencia de operaciones y hay que backtestearlas así.
- El horario de la estrategia (entradas hasta 17:00 ART, cierre 17:55 ART) no entra en la ventana de Nahuel (entradas 11:45 a 13:45, cierre 15:45). Recortarla es otra estrategia y hay que probarla aparte; la réplica muestra que mover el horario cambia el resultado.
- No es scalping en sentido estricto: es seguimiento de tendencia intradía en 5M con salidas de horas. La anotamos acá porque es intradía en US100 con reglas medibles.
- Con stop mediano de 80 puntos y USD 10 de riesgo, el agente de Riesgo tiene que confirmar si el lote mínimo de USTECm alcanza para no arriesgar de más (si el lote mínimo implica más de USD 10, no se puede operar ese día).
- Los datos de la réplica tienen huecos (111 sesiones de 2023 sin datos) y rellenos de otro proveedor.

Siempre excluye las ventanas de no operar del agente de Noticias y respeta los topes del agente de Riesgo y capital.

### Historial de cambios
- 2026-12-12 · v1.0: Se registra como idea desde la búsqueda semanal del sábado. Pendiente: auditoría del agente de Estrategias y lote del agente de Riesgo.
