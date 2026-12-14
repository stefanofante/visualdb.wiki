# 6. Trace an optical measurement

[Home](https://github.com/stefanofante/visualdb/wiki) · [7. Use the assistant and MCP](https://github.com/stefanofante/visualdb/wiki/Use-the-assistant-and-MCP)

1. Choose **Home → Open demo database** and find **Optical filters and calibration**. Open its dashboard. **Optical measurements** displays a gauge, spectra and the source records.
2. Compare the mean with the reference of 50%. The green range extends from 45% to 55%. Use the source rows to check the calculation. Each valid row contributes `100 * transmitted_mw / incident_mw`. The unmodified data have 94 rows. One has zero incident power. The mean of the 93 valid percentages rounds to 32.20%.
3. Open **Filter spectra** and its **Transmittance** analysis. Check the expression in **Formulas**. Change incident power from 10 to 20 mW in the sensitivity view. At 5 mW transmitted, transmittance drops from 50% to 25%.
4. To reuse a result, open a notebook with this sheet as input and inspect the source before running the cell below.

```python
data = dbv.read()
points = [{"nm": r["wavelength_nm"],
           "pct": 100 * r["transmitted_mw"] / r["incident_mw"]}
          for r in data if r["incident_mw"] and r["transmitted_mw"] is not None]
if points:
    dbv.publish("Spectrum", points, x="nm", y="pct", kind="scatter", source=data)
    mean = sum(r["pct"] for r in points) / len(points)
    dbv.publish_scalar("Mean", mean, unit="%", source=data)
```

Save the notebook and link **Spectrum** to a report. Create a dashboard from that report and select the average of **pct**. The saved link identifies the producing notebook and cell. This example records the input scope. Supply row keys when a transformation needs exact contributors. After editing data or code, inspect any stale result, rerun the notebook and save it again. Opening the dashboard does not execute Python.

For a second exercise, compare **Measured T20** before and after treatment. Check how many measurements support each error bar. **Room treatment** opens a workbook with editable absorption coefficients and predicted reverberation time.
