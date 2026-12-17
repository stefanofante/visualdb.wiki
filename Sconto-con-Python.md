# 5. Calcolare lo sconto con Python

[Guida italiana](https://github.com/stefanofante/visualdb/wiki/Guida-italiana) · [English](https://github.com/stefanofante/visualdb/wiki/Use-the-discount-notebook)

## Eseguire il calcolo di gennaio

In **Home → Apri database demo** cerca **Impatto dello sconto: notebook Python** e scegli **Apri notebook**. Verifica che il report di ingresso sia quello delle vendite. L’apertura lascia le celle ferme. Leggi il codice e controlla i parametri nella seconda cella.

```python
discount = 0.10
period_start = "2026-01-01"
period_end = "2026-01-31"
sales_area = "All"
```

[![La cella dei parametri e la barra del notebook](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/discount-start.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/discount-start.png)

Scegli **Esegui tutto**. L’indicatore `[*]` identifica la cella in esecuzione. Quando il kernel torna inattivo, scorri fino alla tabella con lo sconto per prodotto. In caso di errore espandi il risultato della cella.

## Quante lampade occorrono

A gennaio il prezzo è 50 € e il costo unitario 30 €. Il margine su dieci pezzi è 200 €. Con il 10% di sconto il nuovo prezzo è 45 € e ogni pezzo rende 15 €. Dividendo 200 per 15 e arrotondando all’intero superiore si ottengono 14 lampade, quattro in più. Il calcolo mantiene invariati prezzo medio scontato e costo medio delle vendite aggiuntive.

[![Il grafico indica quattro lampade in più con lo sconto del 10%](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/discount-10.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/discount-10.png)

Prova `discount = 0.20`, poi `discount = 0.40`. Esegui tutte le celle dopo ogni variazione. I ricavi e i margini in tabella riguardano le dieci lampade iniziali.

| Sconto | Ricavo | Margine | Pezzi aggiuntivi |
| --- | ---: | ---: | ---: |
| 10% | 450 € | 150 € | 4 |
| 20% | 400 € | 100 € | 10 |
| 40% | 300 € | 0 € | Recupero impossibile |

Al 40% prezzo e costo coincidono. Aumentare il volume lascia il margine a zero e il grafico omette la barra.

## Distinguere due prodotti omonimi

Imposta le date a `2026-04-01` e `2026-04-30`, l’area a `"North"` e lo sconto a `0.10`. Per il prodotto 102 il ricavo scontato è 900 €, il costo 600 € e il margine 300 €, pari al 33,33%. Con `"All"` compare anche il prodotto 101. Entrambi si chiamano **Desk lamp**. Il ricavo del 101 è zero e la percentuale è vuota. Seleziona un valore nel grafico per risalire alle vendite.

[![Righe di origine del risultato pubblicato](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/discount-rows.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/discount-rows.png)

## Riutilizzare il risultato

**Ctrl+Invio** esegue la cella senza spostare il cursore. Su Mac puoi usare anche **Comando+Invio**. **Maiusc+Invio** passa alla successiva. Dopo avere modificato un parametro riesegui anche le celle che lo usano.

Attendi la conclusione della cella che pubblica il risultato e scegli **Salva notebook e collega a un report**. Per una dashboard scegli un campo e l’aggregazione. Se cambiano i dati, ricalcola e salva di nuovo. La lettura del risultato salvato lascia Python inattivo.

Il codice Python ha i permessi del tuo utente. Controlla ogni notebook importato. `dbv.apply()` prepara una proposta. Verifica le righe prima di scegliere **Scrivi nel database**.

In ACUSTICA puoi aprire Python da un foglio o report salvato. Da una scheda sorgente cerca per indirizzo o formula e apri la selezione in un notebook per controllare coordinate e valori.

---

[← Riscontrare i ricavi per area](https://github.com/stefanofante/visualdb/wiki/Ricavi-per-area) · [Indice](https://github.com/stefanofante/visualdb/wiki/Guida-italiana) · [Verificare le misure ottiche →](https://github.com/stefanofante/visualdb/wiki/Misure-ottiche)
