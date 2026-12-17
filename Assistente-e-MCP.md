# 7. Configurare assistente e MCP

[Guida italiana](https://github.com/stefanofante/visualdb/wiki/Guida-italiana) · [English](https://github.com/stefanofante/visualdb/wiki/Use-the-assistant-and-MCP)

L’assistente invia una richiesta a un modello scelto da te. Il server MCP permette a un client esterno di interrogare risorse autorizzate. Le due funzioni si attivano separatamente.

## Preparare un report senza inviare righe

1. Apri il database demo e **Assistente AI** accanto ad **Aiuto**.
2. Scegli la tabella `sale` e i campi `sale_date`, `sales_area`, `quantity` e `unit_price_eur`. Specifica la richiesta.

> Crea un report in sola lettura per gennaio 2026. Per ciascuna area somma la quantità moltiplicata per il prezzo unitario. Ordina le aree per ricavo decrescente.

Se l’assistente è spento, scegli il fornitore e il modello. Puoi usare Ollama locale, un endpoint compatibile, una chiave API o l’accesso ChatGPT con un account abilitato e il runtime richiesto. Verifica la destinazione. Anche la prova di connessione può comportare un costo.

## Controllare l’invio e la proposta

Prima dell’invio leggi richiesta, schema e cronologia inclusa. Per questo report bastano i nomi delle colonne. Per aggiungere valori devi autorizzare il singolo invio di un massimo di 20 righe salvate e 8 KiB. Cambiando destinatario o ripetendo l’invio verifica di nuovo l’anteprima. L’annullamento interrompe l’attesa della risposta.

Controlla che il periodo includa il 31 gennaio e che la moltiplicazione avvenga prima della somma. Apri il report e confronta i ricavi con i [dettagli delle vendite](https://github.com/stefanofante/visualdb/wiki/Ricavi-per-area). North deve precedere South con 300 € e 200 €.

## Autorizzare un client MCP

In **Impostazioni** apri le opzioni di AI e MCP. Scegli stdio oppure HTTP locale. Abilita solo il client necessario e limita database, tabelle, campi e operazioni. Verifica a parte l’autorizzazione a trasmettere valori. Prova la connessione e controlla il registro. Revoca l’accesso al termine della prova.

[![Trasporto e autorizzazioni dei client MCP](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/mcp-settings.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/mcp-settings.png)

Per un risultato salvato del [notebook sullo sconto](https://github.com/stefanofante/visualdb/wiki/Sconto-con-Python) autorizza anche la sorgente SQLite e il report di ingresso. Controlla le colonne pubblicate prima di consentirne la lettura. Se il risultato è obsoleto, ricalcola la cella e salva di nuovo il notebook. La lettura tramite MCP lascia il kernel inattivo.

---

[← Verificare le misure ottiche](https://github.com/stefanofante/visualdb/wiki/Misure-ottiche) · [Indice](https://github.com/stefanofante/visualdb/wiki/Guida-italiana) · [Condividere una maschera →](https://github.com/stefanofante/visualdb/wiki/Condividere-una-maschera)
