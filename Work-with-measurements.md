# 6. Check an optical measurement

[Italiano](https://github.com/stefanofante/visualdb/wiki/Misure-ottiche)

The optical dashboard loads 94 readings but uses 93 to calculate the mean. One reading has zero incident power. Dividing by zero would make its transmittance undefined.

## Find the excluded reading

1. Choose **Home → Open demo database**. Under **Optical filters and calibration**, choose **Dashboard**.
2. On **Optical measurements**, check **Mean transmittance**. The formula calculates `100 * transmitted_mw / incident_mw` for each reading. The mean of the valid percentages is **32.20%**.
3. Choose **Show source rows** under the gauge. Find the excluded row and check its `incident_mw` value.

[![Optical dashboard showing 32.20% mean transmittance from 93 of the 94 measurements](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/optical-dashboard.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/optical-dashboard.png)

The green band runs from 45% to 55%. The mean is **17.80 percentage points** below the 50% reference. The relative difference is **−35.60%** because the gauge divides that difference by the reference.

## Vary incident power

Return to **Optical filters and calibration** and choose **Open analysis**. In the **Filter spectra** sheet, open **Formulas** and inspect the transmittance calculation.

Choose **Vary an input** for `incident_mw`. Try endpoints of 10 and 20 mW with `transmitted_mw` fixed at 5 mW. Doubling incident power halves transmittance from 50% to 25%. The endpoints describe the range you chose for the calculation. Measurement uncertainty appears separately on both axes of the calibration plot.

## Check the mean in Python

1. Expand **Analysis settings**. Set **Rows analysed** to **All filtered rows** and check for **94 rows**. The first page of the sheet may show just 50. Clear any filters or edits that would change the sample.
2. Choose **Open in notebook**, enter `Filter readings` as a new name and choose **Open**. Keep the sheet open. Check that the notebook input is **Filter spectra**.
3. Paste the following code into a Python cell and press **Ctrl+Enter** or **Command+Enter** on macOS.

```python
data = dbv.read()
valid = data.where(
    lambda r: r["incident_mw"] and r["transmitted_mw"] is not None
)
points = [
    {
        "nm": r["wavelength_nm"],
        "T_pct": 100 * r["transmitted_mw"] / r["incident_mw"],
    }
    for r in valid.rows
]
print(len(points), "valid readings out of", len(data.rows))
if points:
    mean = sum(p["T_pct"] for p in points) / len(points)
    dbv.publish("Spectrum", points, x="nm", y="T_pct", kind="scatter", source=data)
    dbv.publish_scalar("Mean T", mean, unit="%", source=data)
    print(f"Mean transmittance {mean:.2f}%")
```

The cell prints `93 valid readings out of 94` and `Mean transmittance 32.20%`. It also publishes a scatter plot and a single value in percent. The check for `None` keeps genuine zero readings of transmitted power.

Under **Spectrum**, choose **Save notebook and link to report**. For a dashboard, choose the mean of `T_pct` and compare it with the original gauge. To use **Mean T** in a sheet formula, choose **Insert a notebook value**. If you change the input or code, run the cell again and save the completed result.

## Compare repeated measurements

The **Measured T20** example plots the mean reverberation time before and after treatment for each third-octave band. Select a point to check its readings. The error bars show the sample standard deviation of three replicates. A single reading has no sample standard deviation.

For a prediction based on surfaces and absorption coefficients, open **Room treatment — SQLite formulas**. Inspect the formulas in **Analyze → Formulas** and compare the two target curves.

---

[Home](https://github.com/stefanofante/visualdb/wiki) | [Previous · Calculate the effect of a discount](https://github.com/stefanofante/visualdb/wiki/Use-the-discount-notebook) | [Next · Use the assistant and connect an MCP client](https://github.com/stefanofante/visualdb/wiki/Use-the-assistant-and-MCP)
