# Analisis tecnico del IBEX 35

Este proyecto proporciona un script en Python para calcular indicadores tecnicos basicos de las acciones del IBEX 35 usando datos de Yahoo Finance.

## Requisitos

```bash
python -m pip install -r requirements.txt
```

## Uso rapido

```bash
python ibex_technical.py
```

## Opciones utiles

- Analizar un subconjunto de tickers:

```bash
python ibex_technical.py --tickers SAN.MC BBVA.MC ITX.MC
```

- Cambiar periodo o intervalo:

```bash
python ibex_technical.py --period 1y --interval 1wk
```

- Guardar el resumen en CSV:

```bash
python ibex_technical.py --output resumen_ibex.csv
```

## Indicadores incluidos

- SMA 20 y SMA 50
- RSI 14
- MACD (12, 26, 9)
- Bandas de Bollinger (20, 2)
- Clasificacion de tendencia y señal simple

> Nota: Este script es solo informativo y no constituye recomendacion de inversion.
