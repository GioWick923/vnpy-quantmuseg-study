---
type: estudio
title: "vn.py (VeighNa) — Estudio a fondo aplicado a QuantMuse-G"
created: 2026-08-29
updated: 2026-08-29
tags: [trading, quant, vnpy, arquitectura, machine-learning, quantmuse-g]
source: "https://github.com/vnpy/vnpy"
epistemic: observation
confidence: 0.9
---

# 🧠 vn.py (VeighNa) — Estudio a fondo aplicado a QuantMuse-G

> Estudio del framework open-source **vn.py (VeighNa)** — 44.6k⭐, MIT, v4.4.0 "AI-Powered".
> Objetivo: extraer las lecciones de arquitectura, abstracción de brokers, pipeline ML y
> utilidades de trading que **QuantMuse-G (MT5/Oanda)** puede robar. Repo clonado en
> `C:/Users/AgentGi/trading/vnpy-study`.

---

## 0. Resumen ejecutivo

vn.py resuelve un problema enorme: **UN mismo motor de estrategias funciona con CUALQUIER
broker** (CTP, Interactive Brokers, Oanda, etc.) porque separa en capas limpias:

| Capa | Archivo | Responsabilidad |
|------|---------|-----------------|
| **Event engine** | `vnpy/event/engine.py` | Bus de eventos productor-consumidor (desacopla brokers de estrategias) |
| **MainEngine** | `vnpy/trader/engine.py` | Orquestador: gateways + engines + apps + DB + datafeed |
| **Modelo de datos** | `vnpy/trader/object.py` | 7 dataclass canónicos (Tick/Bar/Order/Trade/Position/Account/Contract) |
| **Gateway ABC** | `vnpy/trader/gateway.py` | Contrato abstracto que TODO broker implementa |
| **Converter** | `vnpy/trader/converter.py` | Traduce órdenes abstractas a legales por broker |
| **ArrayManager/BarGenerator** | `vnpy/trader/utility.py` | Buffer numpy + indicadores TA-Lib + síntesis de timeframes |
| **Optimizer** | `vnpy/trader/optimize.py` | Grid search + algoritmo genético paralelos |
| **vnpy.alpha** | `vnpy/alpha/` | Pipeline ML-factor completo (Qlib-style) |

**Conclusión principal:** NO adoptar vn.py tal cual (los brokers nativos de Gio, MT5/Oanda,
no tienen gateway oficial). **Robar su arquitectura** — el diseño es portable y directo.

---

## 1. Lección 1 — Bus de eventos (lo más valioso)

**Qué es:** `EventEngine` = sistema publicar/suscribir. Un único hilo consumidor lee una
`queue.Queue` thread-safe y despacha eventos a los handlers registrados por tipo
(`engine.py:48,55-64`). El productor (broker) solo hace `put(event)` y **nunca bloquea**.

**Analogía:** bandeja giratoria de restaurante. La cocina deja el plato; un único
repartidor lo lleva a todos los suscriptores. La cocina no conoce a cada cliente y
ningún cliente bloquea a la cocina.

**Patrones clave:**
- **Productor-consumidor** con cola única → el hilo del broker nunca espera a la estrategia.
- **Observer/publish-subscribe**: `register(type, handler)` con deduplicación (`engine.py:111`).
- **Eventos con prefijo + símbolo**: `'eTick.' + vt_symbol`, `'eOrder.'`, etc. → permite
  suscribirse por instrumento. Las constantes viven en `vnpy/trader/event.py:7-14`.
- **Inyección por constructor**: cada gateway/engine recibe el bus en `__init__`
  (`gateway_class(event_bus, name)`) → testeable con un bus falso.
- **MainEngine = fachada + registro**: `send_order()`, `subscribe()`, `get_tick()`,
  `write_log()` ocultan la complejidad. Cierre en **orden inverso** (eventos → engines → brokers).

**🎯 Aplicar a QuantMuse-G:**
1. Crear `EventBus` con `queue.Queue` + 1 hilo consumidor + `register(type, handler)` con dedup.
2. NUNCA hacer I/O lenta (MT5/Oanda) en un handler en línea: encolar y delegar a workers.
3. Tipos `'eTick.'+symbol`, `'eOrder.'`, `'eTrade.'`, `'ePosition.'`, `'eAccount.'` en un `events.py`.
4. Caché OMS en memoria como **single source of truth**: `ticks[sym]`, `positions[sym]`,
   `orders[id]`; todos consultan vía `get_*`. (Mejora: vn.py no persiste — añade caché en disco/DB.)

**⚠️ Riesgos del patrón (mitigar):**
- Un handler que bloquea congela TODO el sistema → añadir watchdog/timeout por handler.
- Sin prioridades: específicos-antes-que-generales (`engine.py:66-78`). Los lentos retrasan críticos.
- Cola ilimitada = sin backpressure → colas acotadas + política de descarte para HFT.

---

## 2. Lección 2 — Gateway + modelo de datos (el mayor robo)

**Qué es:** dos piezas que hacen a vn.py agnóstico del broker:
1. **Modelo de datos canónico** (`object.py`): 7 dataclass (TickData, BarData, OrderData,
   TradeData, PositionData, AccountData, ContractData). Todos heredan de `BaseData` con
   `gateway_name` + `extra`. Convención clave: **`vt_`** = id global `symbol.exchange`
   (ej. `BTCUSDT.BINANCE`) y `vt_orderid = gateway_name.orderid`.
2. **`BaseGateway(ABC)`** (`gateway.py:33-70`): contrato que todo broker debe implementar:
   `connect(setting)`, `close()`, `subscribe(req)`, `send_order(req)->str`, `cancel_order(req)`,
   `query_account()`, `query_position()`. Plus callbacks `on_tick/on_order/on_trade/on_position/
   on_account/on_contract`. Requisitos: thread-safe, no bloqueante, reconexión, objetos inmutables.

**Analogía:** cargador USB-C universal. El puerto (dataclass + callbacks) es igual para todos;
el cable (gateway) traduce la señal de cada marca. La estrategia solo sabe "conectar a USB-C".

**Flujo de una orden:**
```
Estrategia → OrderRequest → OMS/Converter → Gateway.send_order → Broker
                                                                      ↓ (async callback)
Estrategia ← EVENT_ORDER/EVENT_TRADE ← Gateway.on_* ← Broker
```

**🎯 Aplicar a QuantMuse-G:**
1. Definir `qmg/core/models.py` con los mismos dataclass (Tick/Bar/Order/Trade/Position/Account/Contract).
2. IDs `vt_` con prefijo de gateway → correr demo+real o MT5+Oanda sin colisión.
3. Separar `OrderRequest` (intención) de `OrderData` (estado) → permite paper-trading y auditoría.
4. `BaseGateway(ABC)` + `Mql5Gateway` + `OandaGateway`. **El sistema depende SOLO de la interfaz** →
   agregar un 3er broker = escribir un gateway, no tocar el core.
5. Emitir eventos (no llamadas síncronas broker→estrategia).

**⚠️ Cuidado:** NO copiar las reglas de offsets del futuro chino (SHFE CLOSETODAY/CLOSEYESTERDAY)
a FX/CFD neto sin adaptarlas. El OffsetConverter es específico de mercados largos-cortos.

---

## 3. Lección 3 — vnpy.alpha: pipeline ML-factor (el más relevante)

**Qué es:** módulo de investing por factores con ML, inspirado en **Microsoft Qlib**.
Convierte OHLCV → cientos de factores → modelo ML que predice rentabilidad futura → señal de
ranking → backtest de cartera.

**Pipeline completo:**
```
DATOS (parquet OHLCV, normaliza precios) → FEATURES+LABEL (Alpha158) → PROCESADO (zscore, split TRAIN/VALID/TEST)
→ MODELO (Lasso/LightGBM/MLP) → SEÑAL (predict) → BACKTEST (BacktestingEngine) → MÉTRICAS
```

**Feature engineering (Alpha158):** factores = cadenas de texto evaluadas vectorialmente con
operadores por familia:
- **TS (time-series):** `ts_mean`, `ts_std`, `ts_rank`, `ts_slope`, `ts_delay`, `ts_corr`, `ts_max/min`...
- **CS (cross-section):** `cs_rank`, `cs_mean`, `cs_std` (a través de todos los activos el mismo día).
- **TA:** `ta_rsi`, `ta_atr` (talib). **Math:** `log`, `abs`, `sign`, `pow`...

**Modelos:**
| Modelo | Qué hace | Cuándo |
|--------|----------|--------|
| **Lasso** | Regresión lineal L1 (selección de features, coeficientes→0) | Baseline interpretable, pocos datos |
| **LightGBM** | Gradient boosting de árboles, `mse`, early_stopping en VALID | ⭐ Principal: captura no linealidades |
| **MLP** | Red neuronal | Solo con muchos datos |

**Label:** `forward_return(horizon)` = `close[t+h]/close[t+1]-1` (salta 1 vela para evitar ruido).

**Backtest ML:** `BacktestingEngine` reproduce bar-a-barra; la estrategia pide la señal con
`get_signal()` filtrado por `datetime` actual → **el modelo nunca "ve" el futuro**.

**lab.py (AlphaLab):** almacén persistente (carpetas daily/minute/dataset/model/signal/contract)
que conecta las etapas entre sesiones.

**🎯 Aplicar a QuantMuse-G (forex/XAUUSD, 1 solo par → señal en TIEMPO, no cross-seccional):**
1. Features TS sobre la serie: momentum (`roc_5/10/20/60`, `ma_ratio`, `slope`), volatilidad
   (`std_5/10/20/60`, `atr`), rango (`rsv_5/10/20`, max/min_ratio), estructura de vela
   (`kmid`, `ksft`, `kup/klow`), volumen (`wvma`, `vstd`). Usa `1e-12` en denominadores.
2. Label `forward_return(h=3..20 velas)`, saltando 1 vela.
3. **Split cronológico** TRAIN/VALID/TEST (NUNCA aleatorio) + **walk-forward**.
4. Preprocesado ajustado SOLO con TRAIN (anti-fuga).
5. Modelo: **LightGBM principal** + Lasso como baseline/selector.
6. Señal en tiempo: long si señal > +z_threshold, short si < -z_threshold, flat en zona neutra
   (evita over-trading).
7. Backtest con **comisiones y slippage reales**.

**⚠️ Riesgos:** overfitting (el demo +108%/Sharpe 1.07 está inflado), fuga de info en preprocesado,
el label define todo (horizontes cortos = más costes), sesgo de supervivencia, turnover alto.
**Desconfía de cualquier Sharpe > 2** hasta verlo sobrevivir a costes duplicados + walk-forward OOS.

---

## 4. Lección 4 — Utilidades: indicadores, timeframes y optimización

### ArrayManager (`utility.py:488`)
Buffer circular de arrays **numpy** de tamaño fijo (default 100): open/high/low/close/volume/
turnover/open_interest. `update_bar()` hace shift (`arr[:-1]=arr[1:]`), escribe la nueva al final.
**Indicadores** delegan TODO en **TA-Lib**: SMA, EMA, KAMA, WMA, APO, CMO, MOM, PPO, ROC(ROCR/
ROCP/ROCR100), TRIX, STDDEV, OBV, CCI, ATR, NATR, RSI, **MACD** (tupla), ADX(ADXR/DX),
MINUS_DI/PLUS_DI, WILLR, ULTOSC, TRANGE, **BOLL**, Keltner, **Donchian**, Aroon, MINUS_DM/PLUS_DM...

### BarGenerator (`utility.py:166`)
Sintetiza timeframes mayores desde 1m (o desde ticks): acumula en una barra "en construcción"
y la emite vía callback al completarse. **1m→5m→60m→D** sin pedírselos al broker.
- x-minutos: x debe dividir 60 (2,3,5,6,10,15,20,30).
- Horas: cualquier número. Diaria: requiere `daily_end`.

### Optimizer (`optimize.py`)
- **`OptimizationSetting`**: espacio de búsqueda declarativo (`add_parameter` con rango o valor fijo).
- **Grid search** (`run_bf_optimization`): `itertools.product`, `ProcessPoolExecutor(mp_context='spawn')`
  (crítico en Windows), `tqdm`, `evaluate_func(setting)->dict métricas`, `key_func` para ordenar.
- **Algoritmo genético** (`run_ga_optimization`): DEAP, crossover 2 puntos, NSGA2, `eaMuPlusLambda`,
  caché con `manager.dict` para no re-evaluar combos.

**🎯 Aplicar a QuantMuse-G:**
1. Calcular MACD/EMA/ATR/RSI/BOLL con **talib/pandas_ta**, no a mano (fórmulas estándar + velocidad).
2. Buffer numpy circular + shift en vez de listas sin límite → O(1)/barra, vectorizado.
3. Sintetizar 5m/15m/1H/4H/D desde M1 con el patrón de acumulación (muy útil para XAUUSD sin
   pedir timeframes al broker).
4. Optimizador por fuerza bruta paralela para MACD v2.5 (fast/slow/signal, EMA, umbrales RSI/ATR)
   con `evaluate_func -> dict -> key_func`. Separar definición del espacio (declarativo) del runner.
5. Redondeo al tick (`round_to/floor_to/ceil_to`) para stops/TP en XAUUSD (0.01).

**⚠️ Trampas:** TA-Lib vs MT5/Oanda pueden dar señales inconsistentes (validar); buffer 100 insuficiente
para ADX(200)/MACD(200); timeframes que no dividan 60 no soportados; **grid search = overfitting** —
separar train/test y añadir walk-forward antes de desplegar el MACD optimizado.

---

## 5. Plan sugerido para QuantMuse-G (por fases)

1. **Fase A — Fundaciones:** `qmg/core/models.py` (dataclass) + `EventBus` + `Mql5Gateway`/`OandaGateway`.
2. **Fase B — Utilidades:** ArrayManager (talib) + BarGenerator (síntesis M1→H1→D).
3. **Fase C — Backtest:** motor bar-a-barra + optimizador paralelo (grid + walk-forward).
4. **Fase D — ML (vnpy.alpha style):** FactorEngine TS → LightGBM → señal en tiempo → backtest con costes.
5. **Fase E — Riesgo y persistencia:** OMS single-source + caché en DB + risk manager.

**Regla de oro:** optimizar en los mismos datos que luego se opera, sin separar train/test,
es la trampa nº1 del quant retail. Siempre walk-forward + validación fuera de muestra.

---

## 6. Riesgos globales de copiar vn.py

- **Over-engineering**: el OffsetConverter y los mercados largos-cortos chinos NO aplican a FX/CFD neto.
- **Thread-safety** por convención, no garantizada (inmutabilidad es disciplina manual).
- **Doble fuente de verdad de posiciones** (broker vs derivado) → reconciliación explícita.
- **Backtest es un techo optimista**: no modela impacto, profundidad, slippage ni comisiones completas.

## Fuentes
- Repo: https://github.com/vnpy/vnpy (clonado en `C:/Users/AgentGi/trading/vnpy-study`)
- Documentación oficial: https://www.vnpy.com/docs/cn/index.html
