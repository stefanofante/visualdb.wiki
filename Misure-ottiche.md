# 6. Verificare le misure ottiche

[Guida italiana](https://github.com/stefanofante/visualdb/wiki/Guida-italiana) · [English](https://github.com/stefanofante/visualdb/wiki/Work-with-measurements)

## Trovare la lettura esclusa

Apri **Home → Apri database demo → Filtri ottici e calibrazione → Dashboard**. Per ogni lettura la trasmittanza percentuale è `100 * transmitted_mw / incident_mw`. Sotto l’indicatore scegli **Mostra righe di origine**. Su 94 letture una ha potenza incidente zero. La divisione è indefinita e la media usa le altre 93.

[![Trasmittanza media del 32,20% calcolata su 93 letture valide](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/optical-dashboard.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/optical-dashboard.png)

## Variare la potenza incidente

Torna all’esempio e scegli **Apri analisi**. Nelle formule scegli **Variare un input** per `incident_mw`. Se la potenza trasmessa resta a 5 mW e quella incidente passa da 10 a 20 mW, la trasmittanza scende dal 50% al 25%. Gli estremi descrivono il campo di prova scelto. L’incertezza della calibrazione ha una rappresentazione separata sui due assi.

## Calcolare la media nel notebook

Controlla che l’analisi usi tutte le 94 righe filtrate. La prima pagina del foglio può mostrarne solo 50. Apri un notebook dalla stessa analisi e lascia aperto il foglio degli spettri. Inserisci il codice in una cella Python e premi **Maiusc+Invio**.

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
print(len(points), "letture valide su", len(data.rows))
if points:
    mean = sum(p["T_pct"] for p in points) / len(points)
    dbv.publish("Spectrum", points, x="nm", y="T_pct", kind="scatter", source=data)
    dbv.publish_scalar("Mean T", mean, unit="%", source=data)
    print(f"Trasmittanza media {mean:.2f}%")
```

Controlla i 93 punti e la media del 32,20%. Sotto **Spectrum** puoi scegliere **Salva notebook e collega a un report**. Per confrontare le repliche su altre misure, apri l’esempio del T20 e controlla quante letture contribuiscono alla media di ciascuna banda.

---

[← Calcolare lo sconto con Python](https://github.com/stefanofante/visualdb/wiki/Sconto-con-Python) · [Indice](https://github.com/stefanofante/visualdb/wiki/Guida-italiana) · [Configurare assistente e MCP →](https://github.com/stefanofante/visualdb/wiki/Assistente-e-MCP)
