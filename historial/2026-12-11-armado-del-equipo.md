# Armado del equipo de agentes · 11/12/2026

## Estructura
- Dos proyectos: "Agentes de Trading" (taller: se diseñan y mejoran los agentes) y "Capacitación Trading" (operación diaria). "Construcción del equipo" quedó archivado.
- Repositorio GitHub privado equipo-trading (rama principal: Game), conectado a los dos proyectos. Todo cambio entra por PR que aprueba Nahuel.
- Carpetas: memoria/ (bitácoras por agente), estrategias/ (VIGENTE.md + versiones), scalping/ (registro de estrategias), historial/.
- Modelos: taller en Opus 5.5 (esfuerzo alto); Capacitación con Opus para el coordinador y Sonnet para el día a día, Opus para tareas pesadas.

## Decisiones
- Objetivo: en 12 meses operar como equipo profesional y rentable, multiactivo (índices, forex, cripto). Rentable = expectativa positiva en R sobre 30+ operaciones por estrategia, con costos.
- Regla de expansión: un activo nuevo se suma solo cuando el anterior tiene una estrategia probada en demo.
- Bróker: Exness (demo, MT5) ahora; Interactive Brokers con futuros de índices (MNQ/NQ) cuando crezca el capital. Ahí se habilita el flujo de órdenes real.
- Mejora continua: cada agente lee su bitácora al empezar y propone hasta 3 aprendizajes al cerrar, con evidencia y aprobación de Nahuel. El Coordinador revisa todas las bitácoras una vez por mes.
- Agente 9, Scalping: propone estrategias; Estrategias las audita. Nunca el mismo agente crea y aprueba. Flujo de órdenes desactivado hasta Interactive Brokers.
- Estrategia 10 (soporte 15M + cuña 5M + estructura 1M) reemplaza a la v1 desde el 11/12/2026 y se opera en demo. Backtest en muestra: factor 1,35 con spread, 247 operaciones; falta validar fuera de muestra.
- Las operaciones se separan por estrategia: antes del 11/12/2026 son v1, después estrategia 10. El cambio reinicia el conteo de 30 operaciones sin cambios de reglas.
- La estrategia vigente se lee siempre de estrategias/VIGENTE.md, así los skills no se editan en cada cambio.

## Pendientes
- Guardar las tarjetas de skills que quedaron frenadas (de a una).
- Probar el agente de Scalping en Capacitación Trading.
- Pedirle al agente de Estrategias el diseño de la validación fuera de muestra de la estrategia 10.
- Completar objetivos-nahuel.md.
- Opcional: renombrar la rama Game a main.
