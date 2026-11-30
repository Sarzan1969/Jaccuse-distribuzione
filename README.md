# Jaccuse — distribuzione per i tester

Questo repository serve solo a distribuire l'app ai tester. Il codice sorgente non è qui. Per sapere cos'è il progetto vedi [PROGETTO.md](PROGETTO.md).

## Contenuto

| Percorso | Cosa contiene |
|---|---|
| `Jaccuse.apk` | L'ultima versione dell'app Android |
| `caso-demo-f0.8-r6.caso` | Il caso dimostrativo da giocare, per le app `0.8.x` |
| `README.md` | Questo file: struttura del repository e installazione |
| `PROGETTO.md` | Descrizione del progetto |
| [Releases](../../releases) | Tutte le versioni, una per release, con le note di rilascio e l'APK allegato |

In futuro nella radice ci sarà anche l'editor dei casi per Windows.

**Niente spoiler.** Il file caso contiene anche la soluzione: non aprirlo e non esplorarne il contenuto, importalo e basta. Per lo stesso motivo qui non c'è nessuna descrizione della trama.

## Installazione dell'app

Requisiti: telefono Android 8.0 o successivo, connessione a Internet.

1. Dal telefono apri questa pagina, tocca `Jaccuse.apk` e poi **Download** (oppure scarica l'APK dalla release più recente).
2. Apri il file scaricato. Android chiede di consentire l'installazione da origini sconosciute per l'app con cui l'hai aperto (browser o gestore file): consentila, poi conferma l'installazione. L'app non arriva dal Play Store, quindi l'avviso è normale.
3. **Aggiornamenti:** installa la nuova versione sopra la precedente, le partite restano. Se Android segnala un conflitto di firma, disinstalla prima la versione vecchia (in quel caso le partite salvate si perdono).

## Versioni

L'app si numera `MAGGIORE.MINORE.PATCH`: `MAGGIORE.MINORE` è la versione del formato dei file caso che l'app sa leggere (app `0.8.x` ↔ formato `0.8`); `PATCH` cambia per le correzioni della sola app. I casi di formato diverso vengono rifiutati all'importazione.

I file caso si chiamano `<nome>-f<formato>-r<revisione>.caso`: per esempio un file `...-f0.8-r6.caso` va con le app `0.8.x`.

## Primo avvio

1. **Chiave API.** Incolla nell'app la tua chiave API di Anthropic (vedi la sezione seguente). Resta cifrata sul telefono.
2. **Caso.** Dal telefono apri questa pagina, tocca `caso-demo-f0.8-r6.caso` e poi **Download**. Nell'app, in **Libreria**, usa **Importa caso** e seleziona il file scaricato.
3. Avvia una **Nuova partita** dal caso importato.

L'app è pensata per essere usata anche solo con TalkBack.

## Come creare la chiave API

L'IA che fa da master gira sui modelli Claude di Anthropic: per giocare serve una chiave API personale, e il consumo è pagato dal tuo credito. Conviene farlo dal computer.

1. **Account.** Apri la console di Anthropic, [platform.claude.com](https://platform.claude.com/), e registrati con la tua email.
2. **Credito.** Nella console apri la sezione di fatturazione (Billing) e carica un credito iniziale; bastano pochi euro per provare.
3. **Chiave.** Apri la pagina delle chiavi API, [platform.claude.com/settings/keys](https://platform.claude.com/settings/keys), clicca **Create key** e dai un nome alla chiave (per esempio "Jaccuse").
4. **Copia.** La console mostra la chiave completa (inizia con `sk-ant-`) **una volta sola**: copiala subito. Se la perdi non si può rivedere: creane una nuova.
5. **Nell'app.** Al primo avvio incolla la chiave nella schermata **Chiave API**, poi **Salva** e **Verifica**. Per portarla sul telefono usa un canale privato (per esempio un messaggio a te stesso), poi cancellalo.

**Costi.** Ogni risposta del master costa qualche centesimo; all'uscita da una partita l'app mostra quanto hai speso nella sessione e in totale. Nella console puoi impostare un limite di spesa mensile.

**Riservatezza.** La chiave dà accesso al tuo credito: non condividerla e non mandarla all'autore. Se temi che qualcuno la usi, revocala dalla console e creane una nuova.

## Segnalazioni

Commenti, errori e suggerimenti vanno mandati direttamente all'autore. Dalle partite concluse puoi usare **Esporta log** per allegare il registro della partita.

## Diritti

© Alessandro Pieraccini. Tutti i diritti riservati.
