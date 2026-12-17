# 3. Usare foglio, maschera e report

[Guida italiana](https://github.com/stefanofante/visualdb/wiki/Guida-italiana) · [English](https://github.com/stefanofante/visualdb/wiki/Create-a-sheet-form-and-report)

Apri [l’archivio della prova CSV](https://github.com/stefanofante/visualdb/wiki/Importare-un-CSV). Per i tre documenti scegli l’applicazione `Training`, la connessione a `training.sqlite` e la tabella principale `training_sales`. Mantieni le otto colonne senza aggiungere tabelle collegate.

## Modificare la prima vendita nel foglio

1. Scegli **+** accanto ai fogli. Assegna il nome `Training sales sheet` e crea l’applicazione `Training` se manca. Scegli la sorgente, salva e apri il foglio.
2. Cerca la vendita `sale_id` 1, area North. Fai doppio clic su `quantity`, cambia 6 in 8 e premi Invio.
3. Scegli **Salva** e controlla chiave e quantità nell’anteprima. **Salva modifiche** scrive la riga. **Continua a modificare** torna alla griglia.

[![Controllo della quantità da 6 a 8 per la prima vendita](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sales-review.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sales-review.png)

Se trovi un errore, **F8** porta al valore non valido successivo. In caso di modifica concorrente, confronta il valore iniziale, la tua modifica e quello attualmente salvato.

## Modificare la seconda vendita nella maschera

Scegli **+** accanto alle maschere. Crea `Training sales form` come **Editor di registrazioni** sulla stessa tabella. Salva e apri. Con le frecce raggiungi `sale_id` 2, area South. Cambia `quantity` da 4 a 5, salva e conferma.

## Controllare il totale nel report

Crea `Training sales report` con il **Costruttore di query** sulla stessa sorgente. Salva e apri. Cerca South e verifica la quantità 5. Rimuovi la ricerca per vedere entrambe le righe.

In **Raggruppamento e totali parziali** scegli `sales_area` come livello, `quantity` come campo e `sum` come aggregazione. Applica il raggruppamento. Le quantità 8 e 5 devono dare **13**. In **Viste** puoi salvare il raggruppamento.

[![Quantità per area e totale di 13 lampade](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sales-totals.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sales-totals.png)

---

[← Importare due vendite da CSV](https://github.com/stefanofante/visualdb/wiki/Importare-un-CSV) · [Indice](https://github.com/stefanofante/visualdb/wiki/Guida-italiana) · [Riscontrare i ricavi per area →](https://github.com/stefanofante/visualdb/wiki/Ricavi-per-area)
