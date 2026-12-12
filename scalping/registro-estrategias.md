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

Todavía no hay estrategias registradas.
