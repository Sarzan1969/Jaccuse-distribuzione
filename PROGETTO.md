# Il progetto Jaccuse

Jaccuse è un gioco di ruolo investigativo deduttivo per Android, da giocare in solitario, in cui un'intelligenza artificiale fa da master e interpreta i personaggi non giocanti.

È un **proof of concept (POC)**: una prima versione per verificare l'idea con poche persone fidate, non un prodotto finito.

## L'idea

Il giocatore sceglie un investigatore e affronta un caso. Dialoga liberamente con il master: interroga i personaggi, esplora i luoghi, raccoglie indizi. Il caso è la fonte di verità: fatti, indizi e ciò che ogni personaggio sa sono scritti nel file del caso, e l'IA non li inventa. Ogni personaggio ha carattere, conoscenze e obiettivi propri, quindi lo stesso caso si svolge in modo diverso a ogni partita.

Le prove sulle caratteristiche dell'investigatore (3d6) decidono se un indizio viene trovato o se un personaggio si lascia sfuggire un'informazione. Per accusare un colpevole servono sempre tre elementi: movente, mezzo e opportunità. Per ogni sospettato l'app mostra a che punto è il giocatore su ciascuno di questi elementi.

## Accessibilità

L'app è progettata per essere giocata dall'inizio all'accusa finale anche senza vedere lo schermo, con lo screen reader o la sintesi vocale, e con l'input vocale. Per chi vede offre immagini, mappe e allegati: accessibile, ma non triste.

## Cosa serve per giocare

- Un telefono Android con connessione a Internet.
- Una chiave API di Anthropic personale: l'IA che fa da master gira sui modelli Claude. L'app registra i token consumati e mostra il costo di ogni sessione.
- Un file caso: nel repository c'è il caso dimostrativo.

## Limiti del POC

- Solo Android, solo italiano, solo online.
- APK installato fuori dallo store, firmato con una chiave di sviluppo.
- Nessun controllo della spesa: l'app misura i costi ma non li limita.
- I casi si creano per ora a mano; un editor dei casi per Windows è previsto.

## Diritti

© Alessandro Pieraccini. Tutti i diritti riservati.
