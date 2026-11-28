# OBR model: public finances ready reckoner

An interactive page showing how changes in the economy (growth, inflation, pay, unemployment,
interest rates and so on) feed through to UK tax, spending, borrowing and debt. It is built on
the [OBR's ready reckoner](https://articles.obr.uk/the-obr-ready-reckoner/index.html): you set
the levers, the page turns them into the OBR's economic inputs and applies its elasticities.
Results are **changes from the OBR's forecast**, not forecasts in themselves.

Made by AI in conjunction with economists. Not affiliated with the OBR.

## What's here

- `index.html` – the page
- `assets/reckoner.js` – the calculations (checked against the OBR's spreadsheet)
- `assets/reckoner-levers.js` – how each lever maps onto the OBR's inputs
- `data/fiscal/reckoner.json` – the OBR elasticities and forecast, as a snapshot
- `data/dashboard/since.json` – how the economy has moved since the OBR's forecast (outturns, market prices,
  the Bank of England's newer forecast), for the "What's changed since the forecast" scenario, as a snapshot

The data files are built in [Sturfrymacro](https://github.com/Emily-coding/Sturfrymacro)
(`builders/fiscal/build.py` and `builders/dashboard/since.py`) and copied here.

## Run it locally

```bash
python3 -m http.server 8000
```

then open http://localhost:8000.
