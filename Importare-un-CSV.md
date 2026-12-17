# 2. Importare due vendite da CSV

[Guida italiana](https://github.com/stefanofante/visualdb/wiki/Guida-italiana) · [English](https://github.com/stefanofante/visualdb/wiki/Create-SQLite-and-import-CSV)

Scarica [training-sales.csv](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/downloads/training-sales.csv). Contiene due vendite e una riga di intestazioni. Usa un nuovo database per poter modificare le quantità senza cambiare gli esempi di DBVisual.

## Creare il file

Scegli **Home → Crea database → SQLite**. Inserisci `training`, seleziona una cartella scrivibile e crea il file. DBVisual aggiunge l’estensione. Se `training.sqlite` esiste già, scegli un altro nome e usalo anche nelle prove successive.

## Verificare l’anteprima

In **Database** scegli **Importa CSV**. Nel campo **Nuovo nome tabella** scrivi `training_sales` e seleziona il file scaricato. Imposta la virgola come separatore di colonna, il punto come separatore decimale e l’ordine anno, mese, giorno per le date.

Confronta i valori originali con quelli che verranno memorizzati. Devi trovare due righe e otto colonne.

| Campi | Tipo | Prima vendita |
| --- | --- | --- |
| `sale_id`, `quantity` | Intero | 1 e 6 |
| `sale_date` | Data | 2026-01-10 |
| `sales_area`, `product`, `category` | Testo | North, Desk lamp, Lighting |
| `unit_price_eur`, `production_unit_cost_eur` | Decimale | 50.00 e 30.00 |

Scegli `sale_id` come **Chiave primaria**. I valori devono essere distinti e presenti in ogni riga dopo la conversione. Se lasci la tabella senza chiave, la griglia si aprirà in sola lettura.

[![Anteprima con sale_id come chiave primaria](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sales-csv.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sales-csv.png)

## Creare la tabella

Controlla il DDL. Verifica che il comando crei `training_sales` con `sale_id` come `PRIMARY KEY`, poi conferma l’esecuzione. In **Dati** apri la nuova tabella. A North trovi sei lampade e a South quattro.

[![Creazione della tabella delle vendite](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sales-create.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sales-create.png)

---

[← Aprire un database](https://github.com/stefanofante/visualdb/wiki/Aprire-un-database) · [Indice](https://github.com/stefanofante/visualdb/wiki/Guida-italiana) · [Usare foglio, maschera e report →](https://github.com/stefanofante/visualdb/wiki/Foglio-maschera-e-report)
