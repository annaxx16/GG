# EDGES.md

## Framework de Edges — Umbra PMM v1

### Introducción

Un **Edge** es una hipótesis cuantitativa sobre una ineficiencia observable dentro de los mercados de predicción.

Todo edge implementado en Umbra debe cumplir los siguientes requisitos:

* Ser medible.
* Ser reproducible.
* Poder validarse mediante backtesting.
* Poder monitorearse en producción.
* Tener una justificación estadística clara.

Umbra está diseñado como una plataforma modular donde los edges pueden añadirse, modificarse o eliminarse sin afectar el resto del sistema.

---

# Edge 1 — Overreaction Edge

## Hipótesis

Los participantes del mercado reaccionan de manera exagerada ante nueva información.

El movimiento del precio supera el cambio razonable en la probabilidad real del evento.

## Fundamento

Los mercados presentan:

* FOMO
* Pánico
* Euforia
* Herd Behavior
* Sesgos cognitivos

Estos factores generan desviaciones temporales que posteriormente tienden a corregirse.

## Variables

* Z-Score
* Volume Spike
* Velocity
* Spread Expansion

## Score

```math
ORS = 0.40Z + 0.25VS + 0.20V + 0.15SE
```

## Estrategia

Operar contra movimientos extremos cuando la evidencia indique sobre-extensión.

## Objetivo

Capturar reversión parcial hacia una probabilidad más razonable.

---

# Edge 2 — Information Lag Edge

## Hipótesis

Existe información pública relevante que todavía no ha sido incorporada completamente al precio.

## Fundamento

Los participantes procesan información con retraso.

Polymarket no siempre reacciona instantáneamente.

## Fuentes

* RSS
* APIs gubernamentales
* Resultados electorales
* Encuestas
* Noticias locales
* Documentos regulatorios

## Score

```math
Lag = T_market - T_source
```

## Estrategia

Tomar posiciones antes de que la información sea absorbida completamente por el mercado.

## Objetivo

Capturar convergencia informacional.

---

# Edge 3 — Market Structure Edge

## Hipótesis

Mercados relacionados pueden presentar inconsistencias probabilísticas.

## Ejemplo

Dos eventos mutuamente excluyentes no deberían sumar más de 100%.

## Score

```math
Inconsistency = Σ(P_i) - 1
```

## Estrategia

Operar la convergencia matemática entre mercados relacionados.

## Objetivo

Capturar errores estructurales de pricing.

---

# Edge 4 — Narrative Decay Edge

## Hipótesis

La intensidad emocional de una narrativa disminuye más rápido que la corrección del precio.

## Fundamento

Los participantes extrapolan noticias recientes más allá de su impacto real.

## Variables

* Mentions
* Sentimiento
* Velocity narrativa

## Score

```math
NarrativeDecay =
Mentions_t / Mentions_(t-1)
```

## Estrategia

Entrar después del shock inicial cuando la atención pública comienza a desaparecer.

## Objetivo

Capturar normalización posterior a eventos emocionales.

---

# Edge 5 — Event Volatility Edge

## Hipótesis

Antes de eventos importantes el mercado suele sobreestimar escenarios extremos.

## Eventos

* Debates
* CPI
* FED
* Juicios
* Entrevistas
* Eventos políticos

## Score

```math
VolShock = σ_pre_event
```

## Estrategia

Operar la compresión posterior de volatilidad.

## Objetivo

Capturar reversión post-evento.

---

# Edge 6 — Liquidity Vacuum Edge

## Hipótesis

Mercados con poca profundidad pueden experimentar movimientos desproporcionados.

## Fundamento

Pequeñas órdenes generan cambios significativos en el precio.

## Score

```math
Vacuum = ΔP / Depth
```

## Estrategia

Esperar estabilización y operar reversión.

## Objetivo

Capturar movimientos exagerados provocados por baja liquidez.

---

# Edge 7 — Volume Anomaly Edge

## Hipótesis

Incrementos anormales de volumen suelen preceder movimientos relevantes.

## Fundamento

El capital informado suele actuar antes que el consenso.

## Score

```math
VolumeZ =
(Volume - μ) / σ
```

## Estrategia

Detectar acumulación temprana.

## Objetivo

Identificar actividad informada antes del movimiento principal.

---

# Edge 8 — Spread Expansion Edge

## Hipótesis

La expansión repentina del spread refleja incertidumbre temporal.

## Fundamento

Los proveedores de liquidez se retiran cuando aumenta el riesgo.

## Score

```math
SpreadExpansion =
Spread_t / Spread_avg
```

## Estrategia

Buscar oportunidades cuando el mercado pierde eficiencia temporalmente.

## Objetivo

Capturar normalización del spread.

---

# Edge 9 — Momentum Exhaustion Edge

## Hipótesis

Todo movimiento extremo pierde fuerza eventualmente.

## Variables

* Velocity
* Acceleration

## Score

```math
Exhaustion =
Velocity - Acceleration
```

## Estrategia

Detectar agotamiento de tendencia.

## Objetivo

Capturar reversión tras movimientos acelerados.

---

# Edge 10 — Probability Drift Edge

## Hipótesis

Las probabilidades extremas tienden a regresar hacia niveles históricamente razonables.

## Score

```math
Drift =
P_market - P_historical
```

## Estrategia

Operar convergencia estadística.

## Objetivo

Capturar desviaciones temporales respecto al comportamiento histórico.

---

# Edge 11 — Consensus Divergence Edge

## Hipótesis

Cuando Polymarket diverge significativamente de otras fuentes aparece una oportunidad.

## Fuentes Comparables

* Encuestas
* Modelos electorales
* Mercados relacionados
* Forecasts externos

## Score

```math
Divergence =
P_market - P_external
```

## Estrategia

Operar convergencia hacia el consenso agregado.

## Objetivo

Capturar discrepancias temporales entre fuentes.

---

# Edge 12 — Composite Edge

## Hipótesis

La combinación de múltiples edges es más robusta que cualquier edge individual.

## Score

```math
Composite =
w1*OE +
w2*IL +
w3*MS +
w4*ND +
w5*EV
```

Donde:

* OE = Overreaction Edge
* IL = Information Lag
* MS = Market Structure
* ND = Narrative Decay
* EV = Event Volatility

## Estrategia

Combinar señales ponderadas para generar una única decisión operativa.

## Objetivo

Reducir dependencia de un único patrón de mercado.

---

# Roadmap de Implementación

## Fase 1

* Overreaction Edge
* Mean Reversion
* Volume Anomaly

## Fase 2

* Narrative Decay
* Liquidity Vacuum
* Market Structure

## Fase 3

* Information Lag
* Consensus Divergence

## Fase 4

* Composite Edge Engine

---

# Principio Fundamental

Umbra no busca predecir eventos.

Umbra busca identificar momentos donde la probabilidad implícita del mercado difiere de una estimación razonable de valor justo.

Toda rentabilidad proviene de la explotación sistemática de ineficiencias probabilísticas temporales.
