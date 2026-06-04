# GG PMM v1

## Quantitative Trading Framework for Prediction Markets

### Documento de Arquitectura Estratégica y Filosofía Cuantitativa

Versión: 1.0

---

# 1. Introducción

GG PMM es un sistema cuantitativo diseñado para operar mercados de predicción en Polymarket mediante la identificación y explotación de ineficiencias probabilísticas temporales.

A diferencia de un sistema tradicional de apuestas, GG no intenta predecir eventos futuros con certeza.

El objetivo principal es detectar situaciones donde la probabilidad implícita del mercado diverge de su valor razonable estimado.

La hipótesis central es que los participantes del mercado frecuentemente reaccionan de forma emocional, incompleta o tardía frente a nueva información, generando oportunidades explotables estadísticamente.

---

# 2. Problema

Los mercados de predicción modernos son relativamente eficientes en eventos altamente cubiertos.

Sin embargo, continúan existiendo ineficiencias provocadas por:

* Sobre-reacciones emocionales.
* Procesamiento lento de información.
* Sesgos cognitivos.
* Liquidez imperfecta.
* Cobertura informativa desigual.
* Comportamiento gregario.

Estas ineficiencias generan desviaciones temporales entre:

Probabilidad de mercado ≠ Probabilidad estimada

GG existe para detectar y explotar esas desviaciones.

---

# 3. Tesis Central

El sistema NO intenta responder:

"¿Qué va a ocurrir?"

El sistema intenta responder:

"¿El precio actual refleja correctamente la probabilidad real?"

Toda la arquitectura gira alrededor de esta diferencia.

La rentabilidad proviene de:

* Pricing incorrecto.
* Reversiones probabilísticas.
* Retrasos informacionales.
* Errores colectivos de valoración.

No de predicción perfecta.

---

# 4. Filosofía Operativa

## Principio 1 — Supervivencia

Sin capital no existe estrategia.

Toda decisión debe priorizar:

* Control de drawdown.
* Gestión de riesgo.
* Robustez.

Antes que maximización de retorno.

---

## Principio 2 — Evidencia sobre intuición

Toda hipótesis debe ser:

* Medible.
* Backtesteable.
* Reproducible.

No se aceptan decisiones basadas únicamente en opinión.

---

## Principio 3 — Edge antes que IA

Los modelos complejos no crean ventaja.

La ventaja debe existir primero.

La tecnología únicamente amplifica una ventaja ya demostrada.

---

## Principio 4 — Iteración continua

Los mercados cambian.

Los edges tienen ciclos de vida.

El sistema debe descubrir, validar y reemplazar edges continuamente.

---

# 5. Universo de Mercados

GG no opera todo Polymarket.

El sistema selecciona dinámicamente los mercados con mayor potencial estadístico.

Actualmente el universo operativo se limita a:

* Top 20 mercados por liquidez.
* Mercados con profundidad suficiente.
* Mercados con historial observable.
* Mercados con ejecución viable.

La selección es recalculada periódicamente.

---

# 6. Arquitectura General

El sistema está dividido en cinco capas.

## Capa 1 — Market Discovery

Responsable de:

* Obtener mercados activos.
* Calcular liquidez.
* Clasificar prioridad.
* Seleccionar universo operativo.

Output:

Lista de mercados candidatos.

---

## Capa 2 — Data Engine

Responsable de:

### Datos internos

* Precio.
* Volumen.
* Order Book.
* Spread.
* Liquidez.
* Profundidad.

### Datos externos

* Twitter/X.
* RSS.
* Noticias.
* Reddit.
* Eventos macro.
* APIs especializadas.

Output:

Dataset enriquecido.

---

## Capa 3 — Feature Engine

Transforma datos crudos en señales cuantitativas.

Ejemplos:

### Momentum

* Return 5m
* Return 15m
* Return 1h

### Liquidez

* Spread %
* Depth
* Slippage estimado

### Volatilidad

* Z-Score
* ATR probabilístico
* Volatilidad histórica

### Social

* Sentimiento
* Velocity Score
* Mention Rate

Output:

Vector de features.

---

## Capa 4 — Edge Engine

Núcleo estratégico del sistema.

Cada edge funciona como un módulo independiente.

Los edges generan:

* Señales
* Convicción
* Dirección
* Nivel de riesgo

Cada señal recibe una puntuación.

Posteriormente las señales son agregadas.

---

## Capa 5 — Execution Layer

Responsable de:

* Entradas.
* Salidas.
* Position sizing.
* Gestión de riesgo.
* Kill switch.

Nunca toma decisiones estratégicas.

Solo ejecuta.

---

# 7. Framework de Edges

GG está diseñado como una plataforma de edges.

Cada edge es un módulo reemplazable.

---

## Edge 1 — Overreaction Mean Reversion

Hipótesis:

Los participantes reaccionan excesivamente a eventos recientes.

Señales:

* Spike abrupto.
* Incremento anormal de volumen.
* Sentimiento extremo.

Acción:

Operar reversión parcial.

---

## Edge 2 — Information Lag

Hipótesis:

La información relevante llega antes a ciertas fuentes que al consenso del mercado.

Objetivo:

Detectar información procesable antes de su incorporación total al precio.

---

## Edge 3 — Market Structure

Hipótesis:

Mercados relacionados presentan inconsistencias matemáticas.

Objetivo:

Detectar incoherencias probabilísticas.

---

## Edge 4 — Narrative Decay

Hipótesis:

La atención pública decae más rápido que las expectativas del mercado.

Objetivo:

Operar normalización posterior a eventos emocionales.

---

## Edge 5 — Event Volatility

Hipótesis:

Antes de eventos importantes el mercado sobreestima escenarios extremos.

Objetivo:

Capturar compresión posterior de volatilidad.

---

# 8. Sistema de Ranking

Cada mercado recibe una puntuación.

Score Final =

Liquidity Score +
Edge Score +
Signal Quality +
Risk Adjustment

Los mercados con mayor score reciben prioridad operativa.

---

# 9. Gestión de Riesgo

Principio:

Preservar capital.

Reglas iniciales:

* Riesgo máximo por operación: 1-2%.
* Drawdown máximo operativo: 10%.
* Drawdown crítico: 15%.
* Activación de Kill Switch automático.

---

# 10. Validación

Una estrategia solo se considera válida si supera:

* Backtest.
* Walk Forward.
* Out-of-Sample.
* Paper Trading.
* Stress Testing.

El criterio principal es robustez.

No rentabilidad aislada.

---

# 11. Métricas Principales

Las métricas objetivo son:

* Expected Value (EV)
* Sharpe Ratio
* Profit Factor
* Maximum Drawdown
* Stability Score
* Win Rate ajustado

El Win Rate por sí solo no es una métrica suficiente.

---

# 12. Visión a Largo Plazo

GG no busca construir un bot de apuestas.

Busca construir una plataforma cuantitativa capaz de:

* Descubrir edges.
* Validar hipótesis.
* Operar sistemáticamente.
* Adaptarse a nuevos regímenes de mercado.

El objetivo final es desarrollar una infraestructura de investigación cuantitativa aplicada a mercados de predicción.


Flujo matemático real de GG

Polymarket
    │
    ▼

Top 20 mercados líquidos
    │
    ▼

Order Books + Trades
    │
    ▼

Features

├─ Price Delta
├─ Velocity
├─ Acceleration
├─ Spread
├─ Liquidity
├─ Volume Spike
└─ Z-Score

    │
    ▼

Edge Engine

├─ Overreaction
├─ Mean Reversion
├─ Narrative Decay
├─ Market Structure
└─ Information Lag

    │
    ▼

Fair Probability Model

P_fair

    │
    ▼

Edge

Edge = P_fair - P_market

    │
    ▼

Risk Engine

Kelly
Drawdown
Exposure

    │
    ▼

Execution

Paper Trading

    │
    ▼

Performance

EV
Sharpe
Brier
Drawdown
PnL