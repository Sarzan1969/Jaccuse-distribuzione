# Jaccuse — distribuzione per i tester

Questo repository serve solo a distribuire l'app ai tester. Il codice sorgente non è qui. Per sapere cos'è il progetto vedi [PROGETTO.md](PROGETTO.md).

## Contenuto

| Percorso | Cosa contiene |
|---|---|
| `Jaccuse.apk` | L'ultima versione dell'app Android |
| `README.md` | Questo file: struttura del repository e installazione |
| `PROGETTO.md` | Descrizione del progetto |
| [Releases](../../releases) | Tutte le versioni, una per release, con le note di rilascio e l'APK allegato |

In futuro nella radice ci sarà anche l'editor dei casi per Windows.

I casi da giocare **non** sono in questo repository: ogni tester riceve il file `.caso` privatamente dall'autore.

## Installazione dell'app

Requisiti: telefono Android 8.0 o successivo, connessione a Internet.

1. Dal telefono apri questa pagina, tocca `Jaccuse.apk` e poi **Download** (oppure scarica l'APK dalla release più recente).
2. Apri il file scaricato. Android chiede di consentire l'installazione da origini sconosciute per l'app con cui l'hai aperto (browser o gestore file): consentila, poi conferma l'installazione. L'app non arriva dal Play Store, quindi l'avviso è normale.
3. **Aggiornamenti:** installa la nuova versione sopra la precedente, le partite restano. Se Android segnala un conflitto di firma, disinstalla prima la versione vecchia (in quel caso le partite salvate si perdono).

## Versioni

L'app si numera `MAGGIORE.MINORE.PATCH`: `MAGGIORE.MINORE` è la versione del formato dei file caso che l'app sa leggere (app `0.8.x` ↔ formato `0.8`); `PATCH` cambia per le correzioni della sola app. I casi di formato diverso vengono rifiutati all'importazione.

I file caso si chiamano `<nome>-f<formato>-r<revisione>.caso`: per esempio un file `...-f0.8-r5.caso` va con le app `0.8.x`.

## Primo avvio

1. **Chiave API.** Per giocare serve una chiave API di Anthropic, a tuo carico. L'app ti guida a crearla dalla console di Anthropic e a incollarla: resta cifrata sul telefono. Non condividerla; se temi che qualcuno la usi, revocala dalla console e creane una nuova. Il costo di ogni sessione è mostrato dall'app.
2. **Caso.** Salva sul telefono il file `.caso` che hai ricevuto, poi in **Libreria** usa **Importa caso** e selezionalo.
3. Avvia una **Nuova partita** dal caso importato.

L'app è pensata per essere usata anche solo con TalkBack.

## Segnalazioni

Commenti, errori e suggerimenti vanno mandati direttamente all'autore. Dalle partite concluse puoi usare **Esporta log** per allegare il registro della partita.

## Diritti

© Alessandro Pieraccini. Tutti i diritti riservati.
