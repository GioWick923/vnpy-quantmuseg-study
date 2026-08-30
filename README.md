# 🧠 vn.py (VeighNa) — Estudio de arquitectura aplicado a QuantMuse-G

> **Fork/referencia:** estudio y análisis en profundidad de [`vnpy/vnpy`](https://github.com/vnpy/vnpy)
> (44.6k⭐, MIT, v4.4.0 "AI-Powered"), con foco en **qué robar para QuantMuse-G** (trading MT5/Oanda).

## ¿Qué es esto?

Un análisis de ingeniería inversa del framework open-source **vn.py (VeighNa)** — el framework
de trading cuantitativo en Python más famoso de China. El objetivo NO es adoptar vn.py tal cual
(sus brokers nativos no incluyen MT5/Oanda), sino **extraer su arquitectura** para aplicarla a
un sistema propio.

Estudio realizado con 4 frentes en paralelo sobre ~9k líneas del núcleo:
1. **Event engine + MainEngine** — bus de eventos productor-consumidor
2. **Gateway + modelo de datos** — abstracción de brokers (el mayor robo)
3. **vnpy.alpha** — pipeline ML-factor completo (Qlib-style) ⭐
4. **ArrayManager + BarGenerator + Optimizer** — utilidades de trading

## 🎯 Conclusión en una frase
**No adoptar vn.py; robar su arquitectura.** Separar en capas limpias (event bus, gateway ABC,
dataclass canónicos, pipeline ML, utilidades) es portable a cualquier sistema propio.

## Contenido
| Archivo | Qué contiene |
|---------|--------------|
| `docs/Estudio-vnpy-aplicado-a-QuantMuse-G.md` | El estudio completo sintetizado (6 secciones) |
| `README.md` | Este resumen |

## Referencia del fork
- **Original:** [`vnpy/vnpy`](https://github.com/vnpy/vnpy)
- **Este repo:** análisis y notas de estudio aplicadas a QuantMuse-G
- `upstream` = `vnpy/vnpy` (para trackear el original)

## Aviso
Documentación de estudio y aprendizaje. No es consejo financiero. Los backtests de estrategias
ML tienden a sobreajustarse — siempre validar con walk-forward y costes reales.
