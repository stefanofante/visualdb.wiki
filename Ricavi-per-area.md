# 4. Riscontrare i ricavi per area

[Guida italiana](https://github.com/stefanofante/visualdb/wiki/Guida-italiana) · [English](https://github.com/stefanofante/visualdb/wiki/Understand-revenue-by-area)

In Standard scegli **Home → Apri database demo** e poi **Vendite, costi e margini → Apri analisi**. Le vendite di questo esempio sono indipendenti dalle righe modificate in `training.sqlite`.

## Isolare gennaio 2026

Imposta il periodo dal 1° al 31 gennaio 2026 e scegli **Applica filtri**. Controlla che l’analisi usi tutte le righe filtrate. Se ne trovi meno di due, rimuovi ricerche e filtri di colonna.

| Area | Calcolo | Ricavo | Quota |
| --- | --- | ---: | ---: |
| North | 6 × 50 € | 300 € | 60% |
| South | 4 × 50 € | 200 € | 40% |

[![Ricavi di gennaio per area](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/revenue-january.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/revenue-january.png)

## Risalire alla vendita

Seleziona la fetta **North**. Nei dettagli del valore trovi un’unica vendita, `sale_id` 1 del 10 gennaio. Scorri fino a quantità, prezzo e ricavo. Il comando per localizzare la riga nella sorgente seleziona la vendita nel foglio.

[![Le sei lampade che generano i 300 euro di North](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/revenue-north.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/revenue-north.png)

## Provare una modifica

Cambia la quantità di North da 6 a 8 e premi Invio. In anteprima il ricavo di North sale a 400 €, South resta a 200 € e il totale diventa 600 €. Scegli **Ignora le modifiche** per tornare ai 500 € iniziali.

Con un costo unitario di 30 €, il costo delle dieci lampade è 300 € e il margine è 200 €. Per ottenere il 40% sul totale, scegli **Rapporto tra somme (%)** con margine al numeratore e ricavo al denominatore. Il notebook della prova successiva usa le dieci lampade originali.

---

[← Usare foglio, maschera e report](https://github.com/stefanofante/visualdb/wiki/Foglio-maschera-e-report) · [Indice](https://github.com/stefanofante/visualdb/wiki/Guida-italiana) · [Calcolare lo sconto con Python →](https://github.com/stefanofante/visualdb/wiki/Sconto-con-Python)
