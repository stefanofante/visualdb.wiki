# 8. Condividere una maschera

[Guida italiana](https://github.com/stefanofante/visualdb/wiki/Guida-italiana) · [English](https://github.com/stefanofante/visualdb/wiki/Share-a-record-form)

Usa la [maschera Training sales form](https://github.com/stefanofante/visualdb/wiki/Foglio-maschera-e-report) con una sola tabella SQLite dotata di chiave primaria. Scegli campi diretti. Le relazioni, i filtri di query, i parametri e le regole della maschera impediscono la pubblicazione. Allegati e campi di ricerca restano esclusi.

## Attivare il servizio HTTPS

In **Impostazioni → Maschere condivise** scegli `127.0.0.1` per una prova sullo stesso computer e una porta libera, per esempio `8443`. Per un destinatario sulla rete privata scegli un indirizzo raggiungibile. Inserisci i percorsi assoluti del certificato e della chiave privata corrispondente in formato PEM. Il browser deve riconoscere il certificato per l’indirizzo scelto.

Abilita il servizio e controlla l’indirizzo HTTPS. L’interfaccia desktop e l’API REST rimangono locali.

[![Indirizzo HTTPS e percorsi del certificato e della chiave privata](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sharing-settings.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sharing-settings.png)

## Limitare l’accesso alla prima vendita

Scegli **Pubblica revisione** e imposta l’area di lavoro `Training`, un destinatario riconoscibile e la maschera salvata.

| Opzione | Scelta |
| --- | --- |
| Ruolo | Sola lettura |
| Campi visibili | `sale_id`, `sales_area`, `product`, `quantity` |
| Condizione | `sale_id = 1` |
| Validità | Un’ora |
| Esportazione CSV | Disattivata |

Controlla l’anteprima e conferma la pubblicazione. Il destinatario usa l’indirizzo HTTPS e il token riservato. Conserva la chiave privata sul computer che ospita il servizio.

## Verificare e revocare

Dopo la prova di modifica il destinatario vede la vendita 1, North, Desk lamp, quantità 8. Verifica che la seconda vendita, il costo di produzione e l’esportazione CSV restino inaccessibili. Per consentire un aggiornamento assegna il ruolo **Redattore** e abilita la sola quantità. Il progettista può modificare le etichette della revisione pubblicata.

Revoca il permesso e prova una nuova richiesta con lo stesso token. Per sospendere tutte le condivisioni arresta il servizio.

---

[← Configurare assistente e MCP](https://github.com/stefanofante/visualdb/wiki/Assistente-e-MCP) · [Indice](https://github.com/stefanofante/visualdb/wiki/Guida-italiana)
