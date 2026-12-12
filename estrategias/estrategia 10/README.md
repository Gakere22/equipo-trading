# Estrategias de scalping · 10 · Soporte 15M + cuña 5M + estructura 1M

## Rebote en soporte con cuña en 5M y estructura en 1M (US100, compras y ventas)

> **Estado: VIGENTE, SE OPERA EN DEMO desde el 11/12/2026 (reemplaza a la v1). TESTEADA EN BACKTEST, NO VALIDADA.** Se probó en Python con 5 años de tus precios de Exness (USTECm, 1M y 5M, octubre 2021 a diciembre 2026), con el spread de MT5 incluido. Dio factor 1,35 con spread en 247 operaciones, pero todo es en muestra: las reglas se eligieron mirando esos mismos datos. No se opera con plata: solo en demo, con las reglas de riesgo del plan. Cada operación se anota hasta juntar 30 casos nuevos.

Diseñada por vos el 11/12/2026: soporte en 15M, primer impulso, retroceso entre 38,2% y 61,8%, cuña en 5M y estructura en 1M. La versión de venta es el espejo. La teoría de base (Fibonacci, soportes y resistencias, cuñas, estructura de Dow) está en el Tema Acción del precio; acá van solo las reglas. Horarios en hora argentina. Se supone 1 contrato = USD 1 por punto.

Checklist de una página: [checklist.md](checklist.md).

## 1. La idea

El precio toca un soporte de 15M y rebota con fuerza: es el primer impulso. Después retrocede. Si el retroceso es sano, se frena entre el 38,2% y el 61,8% del impulso, y lo hace de a poco: en 5M dibuja una cuña descendente, con máximos y mínimos cada vez más bajos pero cada vez más juntos. Cuando una vela rompe la cuña hacia arriba, los vendedores se están quedando sin fuerza.

La ruptura sola no alcanza: muchas son falsas. Por eso se espera que en 1M el precio arme una estructura alcista: un mínimo más alto y un cierre por encima del último máximo. Recién ahí se entra. El stop va detrás del 78,6% del impulso y el objetivo es 2R.

> **En una frase.** Soporte 15M → primer impulso → retroceso que gira entre 38,2% y 61,8% → cuña en 5M rota a favor → mínimo y máximo crecientes en 1M → entrada, stop en 78,6% − 3 y objetivo 2R. Venta: lo mismo al revés.

### Por qué cada paso

| Versión probada (compras, stop 78,6%, 2R) | Operaciones | Factor con spread |
|---|---|---|
| Solo retroceso 38,2-61,8% y vela alcista | 1.287 | 0,91 |
| + cuña en 5M | 275 | 1,01 |
| + soporte en 15M + cuña | 186 | 1,09 |
| + estructura en 1M (la estrategia 10) | 123 | 1,21 |

Cada filtro deja menos operaciones pero de mejor calidad. Lo que no ayudó: entrar antes con la primera vela de 1M que rompe la cuña (0,91), el objetivo en el máximo anterior (0,75), el stop bajo la cuña (1,06), el stop bajo el mínimo de 1M (0,65) y el RSI sobrevendido en 1M (no cambia nada).

## 2. Reglas paso a paso (compra)

Máximos y mínimos de pivote: una vela es mínimo si las N velas de cada lado tienen mínimos más altos (N = 3 en 15M, 5M y 1M). Todo con velas cerradas. ATR = promedio del rango verdadero de las últimas 14 velas de 15M.

| Paso | Regla medible |
|---|---|
| 1 · Soporte (15M) | El mínimo A (pivote de 15M) está a 0,5 ATR de 15M o menos de un mínimo de pivote anterior de 15M, formado entre 3 horas y 5 días antes. Ese mínimo anterior es el soporte. |
| 2 · Primer impulso (15M) | De A al primer máximo de pivote de 15M (B), sin mínimos más bajos que A en el medio. Tamaño B − A ≥ 1,5 ATR de 15M. B se confirma 3 velas de 15M después (45 minutos). |
| 3 · Zona (Fibonacci) | 38,2% = B − 0,382 × (B − A). 61,8% = B − 0,618 × (B − A). El retroceso tiene que llegar al 38,2% y nunca perforar el 61,8%. Si supera B antes de dar entrada, se descarta. |
| 4 · Cuña descendente (5M) | Con los pivotes de 5M desde B: los dos últimos máximos bajan, los dos últimos mínimos bajan y la línea de máximos cae más rápido que la de mínimos (convergen). B cuenta como primer máximo. |
| 5 · Ruptura (5M) | Vela alcista de 5M que cierra arriba de la línea de máximos, con la vela anterior cerrada debajo. Tiene 4 horas desde que se confirmó B. |
| 6 · Estructura (1M) | Después de la ruptura: un mínimo de pivote de 1M más alto que el mínimo del retroceso, y después una vela de 1M que cierra arriba del máximo hecho entre la ruptura y ese mínimo. Máximo 60 minutos. Si el precio perfora el mínimo del retroceso, se cancela. |
| 7 · Entrada | A mercado en la apertura de la vela de 1M siguiente. |
| 8 · Stop y objetivo | Stop = B − 0,786 × (B − A) − 3 puntos. Objetivo = entrada + 2 × riesgo. Una entrada por impulso. |
| 9 · Riesgo | USD 10 por operación: lote = 10 / (entrada − stop). Con stops de 70 a 100 puntos, el lote queda entre 0,10 y 0,14. |

> **Choca con tus reglas de horario.** En 5 años solo 13 entradas cayeron entre las 11:00 y las 14:00, y la operación mediana duró 7 horas. La mayoría sale de noche. Con tu ventana 11:45-13:45 y el corte de las 15:45 casi no habría operaciones, y las que hubiera cerrarían antes del objetivo. Para observarla, anotá los casos a cualquier hora; operarla de verdad exigiría cambiar el horario o probar una versión con horario fijo.

**Venta (espejo).** Resistencia de 15M (máximo A cerca de un máximo de pivote anterior), primer impulso bajista hasta el primer mínimo de pivote B, retroceso que sube al 38,2% sin pasar el 61,8%, cuña ascendente en 5M (máximos y mínimos que suben, la línea de mínimos sube más rápido), vela bajista que cierra debajo de la línea de mínimos, y en 1M un máximo más bajo y un cierre debajo del mínimo previo. Stop = B + 0,786 × (A − B) + 3. Objetivo 2R.

## 3. Ejemplo completo (18/11/2026, compra)

![USTECm 5M, 18/11/2026 (hora argentina): compra de la estrategia 10](img/ejemplo-5m.png)

| Paso | Lectura | Cuenta |
|---|---|---|
| Soporte 15M | Mínimo de pivote del 17/11 a las 15:00 en 26.877,39. A = 26.869,90 (18/11, 13:15). ATR 15M = 137,9 | \|26.869,90 − 26.877,39\| = 7,5 ≤ 0,5 × 137,9 = 68,9 ✓ |
| Impulso | B = 27.269,64 (14:30), primer máximo de pivote después de A | B − A = 399,74 ≥ 1,5 × 137,9 = 206,8 ✓ |
| Zona | 38,2% = 27.269,64 − 152,70 = 27.116,94. 61,8% = 27.269,64 − 247,04 = 27.022,60 | Mínimo del retroceso 27.038,14: llegó al 38,2% y no perforó el 61,8% ✓ (retroceso 57,9%) |
| Cuña 5M | Máximos de pivote que bajan, mínimos que bajan menos | Vela de 17:05 cierra arriba de la línea ✓ |
| Estructura 1M | Mínimo creciente a las 17:12 (arriba de 27.038,14). Máximo previo 27.127,12 | Vela de 17:17 cierra 27.127,6 > 27.127,12 ✓ |
| Entrada y salida | Apertura de 17:18: 27.127,64. Stop = 27.269,64 − 0,786 × 399,74 − 3 = 26.952,44 | Riesgo 175,2. Objetivo 27.127,64 + 350,4 = 27.478,03. Llegó a las 21:35: +2R |

![El mismo caso en 1M: estructura de mínimos y máximos crecientes](img/ejemplo-1m.png)

Fijate que después de entrar el precio bajó casi hasta el mínimo del retroceso. Con el stop en el 78,6% hubo lugar para aguantar. Con un stop bajo el mínimo de 1M (más chico) esta operación se perdía: por eso esa variante dio 0,65.

## 4. Backtest en 5 años de Exness

Script de Python con tus datos de MT5: USTECm en 1M (1.766.955 velas) y en 5M, del 27/10/2021 al 10/12/2026. Se descuenta el spread que registró MT5 en la vela de entrada. Si en la misma vela se tocan stop y objetivo, cuenta como stop. Compras y ventas se probaron por separado.

| | Ops. | Ganadoras | Factor sin costos | Factor con spread | R por operación | Caída máx. (R) |
|---|---|---|---|---|---|---|
| Compras | 123 | 39,8% | 1,32 | 1,21 | +0,14 | 13,7 |
| Ventas | 124 | 45,2% | 1,65 | 1,51 | +0,29 | 11,5 |
| Total | 247 | 42,5% | 1,48 | 1,35 | +0,22 | 24,6 |

| Ops. · factor con spread | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|
| Compras | 27 · 0,63 | 16 · 1,04 | 29 · 1,62 | 23 · 0,84 | 27 · 2,10 |
| Ventas | 25 · 1,02 | 24 · 1,03 | 22 · 1,20 | 27 · 2,80 | 24 · 1,96 |
| Total | 52 · 0,80 | 40 · 1,03 | 51 · 1,43 | 50 · 1,64 | 51 · 2,03 |

![Estrategia 10 en 5 años de Exness (oct 2021 - dic 2026)](img/curva-backtest.png)

- **Lo bueno.** Las reglas se armaron mirando solo las compras y las ventas se probaron después sin cambiar nada: dieron 1,51. Con 247 casos, la ganancia por operación (+0,22R) es más del doble de su margen de error.
- **Lo flojo.** De 2021 a 2023 empata (factor 0,94); la ganancia viene de 2024-2026 (1,68). Se eligieron el stop, el paso de 1M y el objetivo entre varias opciones: el resultado real probablemente sea más bajo.
- **Pocas operaciones.** Unas 50 por año entre compras y ventas, casi todas fuera de tu horario.
- **Pine 10.** Está en Estrategias > Pine Scripts para verla en TradingView (gráfico de 1M). Es una traducción del script de Python: solo se revisó la sintaxis. TradingView carga pocas semanas de 1M, así que su backtest va a tener pocas operaciones.

## 5. Cómo practicarla

1. Cargá el Pine 10 en un gráfico de 1M del US100. La tabla de arriba a la derecha te dice si hay un setup de compra o de venta activo y en qué paso está.
2. Cuando aparezca una entrada (C10 o V10), operala en demo con USD 10 de riesgo, sin operar 15 minutos antes ni después de datos importantes, y anotala en la planilla con ID, hora, A, B, mínimo del retroceso, entrada, stop, objetivo y resultado en R.
3. Sacá captura de 15M, 5M y 1M y guardalas en "Capturas de operaciones" con el ID.
4. Cuando tengas 30 casos nuevos (desde el 11/12/2026), comparamos su factor con el 1,35 del backtest. Si da 1,3 o más con costos, se puede pensar en operarla en demo con su horario.

### Errores típicos

- Marcar el soporte a ojo: tiene que ser un mínimo de pivote anterior a 0,5 ATR o menos.
- Usar un impulso que no es el primero: B es el primer máximo de pivote después de A.
- Aceptar un retroceso que pasó el 61,8% "por poco": ese caso ya no vale.
- Dibujar la cuña con líneas paralelas: es un canal, no una cuña. Las líneas tienen que juntarse.
- Entrar con la ruptura de 5M sin esperar la estructura de 1M: esa versión dio 1,09 en compras.

## 6. Ejercicios

**E10-N1.** Compra. A = 25.000, B = 25.300, ATR de 15M = 120. a) ¿El impulso es válido? b) Calculá el 38,2%, el 61,8% y el stop.

**E10-N2.** Con los datos de N1, el retroceso llega a 25.100. ¿Sigue valiendo el setup?

**E10-N3.** Venta. Resistencia: A = 26.500, B = 26.200. El retroceso sube hasta 26.340. a) ¿Está en zona? b) Stop. c) Si entrás en 26.290, ¿cuál es el riesgo y el objetivo? d) ¿Qué lote usás para arriesgar USD 10?

**E10-N4.** A = 25.010. Mínimos de pivote anteriores de 15M: 24.940, 25.070 y 25.200. ATR de 15M = 100. a) ¿Hay soporte? b) ¿Y si el ATR fuera 130?

**E10-N5.** En 5M, máximos de pivote: 25.250 (10:00) y 25.210 (10:30). Mínimos de pivote: 25.150 (10:15) y 25.130 (10:45). a) ¿Es una cuña descendente? b) ¿Cuánto vale la línea de máximos en la vela de 11:00? c) La vela de 11:00 es alcista y cierra en 25.175, y la de 10:55 cerró en 25.165. ¿Hay ruptura?

**E10-N6.** Siguiendo N5 (mínimo del retroceso 25.130), en 1M se forma un mínimo de pivote en 25.142. El máximo entre la ruptura y ese mínimo fue 25.185. Una vela de 1M cierra en 25.186. ¿Entrás? ¿Y si el mínimo de pivote hubiera sido 25.128?

**E10-N7.** En 100 operaciones ganás 45 a 2R y perdés 55 a 1R; el spread cuesta 0,06R por operación. a) ¿Cuánto ganás por operación? b) ¿Cuál es el factor sin costos?

### Respuestas

**E10-N1.** a) B − A = 300 ≥ 1,5 × 120 = 180: sí. b) 38,2% = 25.300 − 114,6 = 25.185,4; 61,8% = 25.300 − 185,4 = 25.114,6; stop = 25.300 − 235,8 − 3 = 25.061,2.

**E10-N2.** No: 25.100 perforó el 61,8% (25.114,6). Se descarta aunque después rebote.

**E10-N3.** a) 38,2% = 26.200 + 114,6 = 26.314,6; 61,8% = 26.385,4. 26.340 llegó al 38,2% sin pasar el 61,8%: sí. b) 26.200 + 235,8 + 3 = 26.438,8. c) Riesgo 148,8; objetivo 26.290 − 297,6 = 25.992,4. d) 10 / 148,8 = 0,067 → 0,06.

**E10-N4.** a) Tolerancia 0,5 × 100 = 50. Distancias: 70, 60 y 190. Ninguna ≤ 50: no hay soporte. b) Tolerancia 65: 25.070 está a 60: sí.

**E10-N5.** a) Máximos bajan (−40 en 6 velas = −6,67 por vela), mínimos bajan (−20 en 6 = −3,33 por vela); la línea de máximos cae más rápido: sí. b) 12 velas desde las 10:00: 25.250 − 6,67 × 12 = 25.170. c) En 10:55 la línea valía 25.176,7 y la vela cerró 25.165 (debajo); en 11:00 cierra 25.175 > 25.170 y es alcista: sí.

**E10-N6.** Sí: 25.142 > 25.130 es un mínimo creciente y 25.186 > 25.185. Con 25.128 no: perforó el mínimo del retroceso y se cancela.

**E10-N7.** a) 0,45 × 2 − 0,55 − 0,06 = +0,29R. b) 90 / 55 = 1,64.

---

*Estrategias de scalping · Material de estudio · Plan de capacitación v2. Convertido a Markdown desde "10 Soporte 15M, cuña 5M y estructura 1M - material de estudio.pdf" (11/12/2026) sin cambios en las reglas.*

## Historial de cambios
- 2026-12-11: Versión original (convertida del PDF).
- 2026-12-12: Pasa a vigente y se opera en demo desde el 11/12/2026, en reemplazo de la v1. Se agrega la regla de noticias: no se opera 15 minutos antes ni después de datos importantes. Las reglas de entrada, stop y objetivo no cambian.
