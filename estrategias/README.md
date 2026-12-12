# Estrategias

Acá se guardan las versiones de la estrategia de trading. Cada versión es un archivo aparte y no se pisa: si cambia una regla, se crea una versión nueva.

**La estrategia vigente está en [VIGENTE.md](VIGENTE.md).** Los agentes leen ese archivo al empezar.

## Nombre de los archivos

`vN-activo.md`, por ejemplo `v1-us100.md`, `v2-us100.md`.

## Qué tiene cada versión

- **Versión y fecha.**
- **Estado:** en prueba, vigente, reemplazada o descartada.
- **Activo, sesión y horario** (hora argentina).
- **Setup de entrada:** sesgo, zona y gatillo, paso a paso.
- **Stop loss y salidas.**
- **Riesgo y tamaño de posición.**
- **Cuándo no operar.**
- **Cambios respecto de la versión anterior:** qué cambió, por qué y con qué datos se justificó.

## Reglas

- Una versión solo cambia con datos (backtest, demo o journal), no por una sola operación.
- La versión vigente es una sola por activo. Las anteriores quedan como descartadas, no se borran.

## Historial de versiones

| Versión | Fecha | Estado | Resumen |
|---|---|---|---|
| v1 US100 | 2026-12-02 | Reemplazada el 11/12/2026 por la estrategia 10 | Tendencia en 15M, retroceso 50-61,8% en 5M, gatillo en 1M. Archivo: [v1-us100.md](v1-us100.md). |
| Estrategia 10 | 2026-12-11 | Vigente (en demo, backtest en muestra, sin validar) | Soporte 15M, retroceso 38,2-61,8%, cuña 5M, estructura 1M, stop 78,6% − 3, objetivo 2R. Archivo: [estrategia 10/README.md](estrategia%2010/README.md). |
