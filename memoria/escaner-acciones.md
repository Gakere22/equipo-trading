# Bitácora: Escáner de acciones

Bitácora del agente Escáner de acciones argentinas y CEDEARs (skill `trading-escaner-acciones`, agente 10). Los aprendizajes salen del proyecto Capacitación Trading y solo entran acá cuando Nahuel los aprueba.

## Aprendizajes vigentes
- 2026-12-12: Modo estudio. El escaneo arma listas para observar y aprender; no se opera acciones argentinas ni CEDEARs hasta que Nahuel habilite el activo. Fuente: decisión de Nahuel al crear el agente.
- 2026-12-12: Marco temporal diario, para swing trading. El semanal solo como contexto. Fuente: decisión de Nahuel.
- 2026-12-12: ADX(14) mayor a 25 con +DI sobre -DI para considerar tendencia fuerte. Fuente: decisión de Nahuel.
- 2026-12-12: Fuentes: TradingView (BCBA) y Finviz para prefiltrar los subyacentes de los CEDEARs. Finviz no tiene ADX, EMA ni acciones de BYMA. Fuente: decisión de Nahuel.
- 2026-12-12: Liquidez mínima: monto operado promedio de 20 ruedas de USD 100.000 por día (pesos pasados al CCL). En CEDEARs, el subyacente además opera más de 1 millón de acciones por día. Debajo de eso, el papel es ilíquido y no entra como alcista completo. Fuente: valor recomendado, aprobado por Nahuel.
- 2026-12-12: No se compara el escaneo con la estrategia 10, que es de scalping intradía en el US100. Fuente: decisión de Nahuel.

## Errores a no repetir
Todavía no hay errores registrados.

<!-- Formato: - AAAA-MM-DD: <error>. Ahora: <qué se hace distinto>. -->

## Preguntas abiertas
Todavía no hay preguntas abiertas.

<!-- Formato: - <pregunta> -->

## Lista de seguimiento
Todavía no hay escaneos aprobados.

<!-- Formato: - AAAA-MM-DD (datos del <fecha>): <ticker> · <alcista completo / parcial> · <qué falta>. -->

## Historial de cambios
- 2026-12-12: Se crea la bitácora junto con el agente Escáner de acciones (agente 10 del equipo), con los criterios aprobados por Nahuel, incluido el umbral de liquidez. Se suma la sección Lista de seguimiento para que el agente compare cada escaneo con el anterior.
