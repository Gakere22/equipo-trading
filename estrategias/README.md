# Estrategias

Acá se guardan las versiones de la estrategia de trading. Cada versión es un archivo aparte y no se pisa: si cambia una regla, se crea una versión nueva.

## Nombre de los archivos

`vN-activo.md`, por ejemplo `v1-us100.md`, `v2-us100.md`.

## Qué tiene cada versión

- **Versión y fecha.**
- **Estado:** en prueba, vigente o descartada.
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
| v1 US100 | 2026-12-02 | Vigente | Tendencia en 15M, retroceso 50-61,8% en 5M, gatillo en 1M. Archivo pendiente de subir. |
