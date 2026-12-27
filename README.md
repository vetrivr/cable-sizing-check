# Cable sizing check

A single-page calculator for preliminary checks on three-phase XLPE cables: derated current capacity, voltage drop and conductor short-circuit withstand.

Open `index.html` in a browser.

## Method
- Load current: I = P / (√3 · V · pf)
- Voltage drop: √3 · I · L · (R cosφ + X sinφ) / n
- Short circuit: S ≥ I_sc · √t / k (k = 143 copper, 94 aluminium; XLPE, 90 °C to 250 °C)

Results are for preliminary use and must be verified by a qualified engineer.
