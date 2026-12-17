# Guida a DBVisual

[English](https://github.com/stefanofante/visualdb/wiki) · [DBVisual 1.2.5.0 del 15 dicembre 2026](https://github.com/stefanofante/visualdb/releases/tag/v1.2.5.0) · [Novità della versione](https://github.com/stefanofante/visualdb/blob/v1.2.5.0/CHANGELOG.md)

## Scaricare e installare

| Edizione | Download | Byte |
| --- | --- | ---: |
| Standard | [Windows x64 (.exe)](https://github.com/stefanofante/visualdb/releases/download/v1.2.5.0/DBVisual-1.2.5.0-Windows-x64-Setup.exe) | 356660100 |
| Standard | [macOS ARM64 (.dmg)](https://github.com/stefanofante/visualdb/releases/download/v1.2.5.0/DBVisual-1.2.5.0-macOS-arm64.dmg) | 84347752 |
| ACUSTICA | [Windows x64 (.exe)](https://github.com/stefanofante/visualdb/releases/download/v1.2.5.0/DBVisual-ACUSTICA-1.2.5.0-Windows-x64-Setup.exe) | 357679711 |
| ACUSTICA | [macOS ARM64 (.dmg)](https://github.com/stefanofante/visualdb/releases/download/v1.2.5.0/DBVisual-ACUSTICA-1.2.5.0-macOS-arm64.dmg) | 85148201 |

Su Windows 10 o 11 x64 esegui il programma di installazione e apri l’edizione dal menu Start. Su Mac con chip Apple apri l’immagine disco e trascina l’app in Applicazioni. Prima dell’installazione verifica [dimensioni, SHA-256 e requisiti](https://github.com/stefanofante/visualdb/blob/master/docs/packaging.md).

**Standard** si apre sulla Home. Puoi usare un archivio esistente o scegliere **Apri database demo**. **ACUSTICA** apre il catalogo di dieci quaderni. Ogni quaderno ha un database SQLite modificabile. Per esempio, nel quaderno di analisi tonale puoi controllare le formule delle celle e confrontare cinque grafici. Con **Home** torni al catalogo. Entrambe le edizioni includono Python.

## Excel e database nella versione in sviluppo

Gli installer in questa pagina sono della 1.2.5.0. Le istruzioni seguenti
riguardano il [codice in sviluppo](https://github.com/stefanofante/visualdb/tree/master).

1. Scegli **Importa Excel**, controlla foglio e intervallo e indica i campi
   chiave. Per una relazione composta associa ogni campo della chiave padre.
   Controlla il numero di righe e il codice SQL prima di importare.
2. Scegli **Crea applicazione da Excel**. Nella mappa dei fogli segui ← per
   risalire all’origine e → per vedere quale scheda usa i valori. Il calcolo
   può dipendere anche da fogli nascosti. Le macro rimangono nel file originale
   e DBVisual le esclude. Controlla le formule irrisolte e confronta i risultati
   con un nuovo calcolo in Excel.
3. Salva una misura e riutilizzala in una maschera dei risultati. Controlla il
   contributo di ciascuna chiave alla variazione. Se il periodo è incompleto,
   la variazione dell’intero totale resta da verificare.
4. Nel confronto moltiplica il dato osservato per il fattore che lo porta
   nell’unità del riferimento. Per passare dai grammi ai chilogrammi usa 0.001.
   Prima di applicare le correzioni controlla direzione e valori in anteprima.
   Le eliminazioni richiedono una conferma separata.

Per distribuire un’applicazione, esporta il pacchetto e associalo alle
connessioni locali durante l’installazione. Controlla le azioni consentite nel
Runtime. Prova le regole locali prima di attivarle. Se usi l’assistente, verifica
quali campi condividi e controlla ogni oggetto proposto prima di salvarlo.

## Scegliere una prova

| Guida | Risultato |
| --- | --- |
| [1. Aprire un database](https://github.com/stefanofante/visualdb/wiki/Aprire-un-database) | Verifica il percorso e i permessi prima di modificare una riga. |
| [2. Importare due vendite da CSV](https://github.com/stefanofante/visualdb/wiki/Importare-un-CSV) | Crea un archivio SQLite e assegna una chiave primaria. |
| [3. Usare foglio, maschera e report](https://github.com/stefanofante/visualdb/wiki/Foglio-maschera-e-report) | Modifica le due quantità e verifica che la somma sia 13. |
| [4. Riscontrare i ricavi per area](https://github.com/stefanofante/visualdb/wiki/Ricavi-per-area) | Risalendo dal grafico alla vendita, verifica perché North vale il 60%. |
| [5. Calcolare lo sconto con Python](https://github.com/stefanofante/visualdb/wiki/Sconto-con-Python) | Calcola quante lampade occorrono per recuperare il margine di gennaio. |
| [6. Verificare le misure ottiche](https://github.com/stefanofante/visualdb/wiki/Misure-ottiche) | Trova la lettura esclusa dalla media e pubblica lo spettro. |
| [7. Configurare assistente e MCP](https://github.com/stefanofante/visualdb/wiki/Assistente-e-MCP) | Controlla il contenuto di una richiesta e limita i dati visibili a un client. |
| [8. Condividere una maschera](https://github.com/stefanofante/visualdb/wiki/Condividere-una-maschera) | Consenti la lettura di una vendita per un’ora. |

## Quale archivio usare

Per le prove 2, 3 e 8 scarica [training-sales.csv](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/downloads/training-sales.csv) e crea un file separato, `training.sqlite`. Le modifiche delle quantità restano in quell’archivio.

Per le prove da 4 a 7 scegli **Home → Apri database demo** in Standard. Al primo accesso DBVisual crea una copia personale con sette esempi. Le guide usano i valori iniziali della 1.2.5.0. Se i risultati differiscono, verifica le date, i filtri e le modifiche salvate. Una copia creata con una versione precedente può contenere meno vendite.

![Indice del database demo con accesso ad analisi, dati e notebook](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/demo-chooser.png)

Nelle schermate l’interfaccia è in inglese. I passaggi riportano i comandi in italiano. **Aiuto** apre il manuale offline, disponibile in sei lingue.
