# 1. Aprire un database

[Guida italiana](https://github.com/stefanofante/visualdb/wiki/Guida-italiana) · [English](https://github.com/stefanofante/visualdb/wiki/Open-an-existing-database)

## Aprire un file o collegarsi a un server

1. Nella **Home** scegli **Apri database** per un file SQLite o DuckDB. Estrai prima gli eventuali archivi ZIP. Nella finestra desktop puoi anche trascinare il file. Se usi il browser, indica il percorso sul computer che esegue DBVisual.
2. Scegli il tipo di database e inserisci la passphrase se richiesta. Per aprire SQLite cifrato con SQLCipher occorre il driver facoltativo.
3. Controlla il nome nell’intestazione e la cartella che distingue eventuali omonimi. Le proprietà mostrano il percorso completo. DBVisual registra la connessione dopo aver verificato il file.

Per un server scegli **Connetti a un server**. Imposta il motore, l’indirizzo, la porta, il database e le credenziali. Prova la connessione prima di salvarla. Per SQL Server serve un driver ODBC sul computer.

## Trovare una tabella

In **Dati** cerca il nome della tabella o della vista e scegli **Apri**. Per la prova con dati dimostrativi, apri il database demo e cerca `sale`. Una tabella senza chiave primaria si consulta in sola lettura. Usa **Struttura** per esaminare le colonne e **Relazioni** per verificare le chiavi esterne.

[![La tabella sale nel database demo](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sale-table.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sale-table.png)

## Riprendere il lavoro

Torna alla Home per scegliere un altro archivio. I documenti aperti restano nelle schede. Prima di chiuderne una controlla le modifiche da salvare o scartare. In **Impostazioni** puoi attivare **Ripristina le schede all’avvio**. I dati vengono riletti all’apertura.

Se sposti un file aggiorna il percorso della connessione originale. Per un archivio recuperato da un backup crea una connessione distinta, così puoi mantenere separate definizioni e autorizzazioni.

---

[Indice](https://github.com/stefanofante/visualdb/wiki/Guida-italiana) · [Importare due vendite da CSV →](https://github.com/stefanofante/visualdb/wiki/Importare-un-CSV)
