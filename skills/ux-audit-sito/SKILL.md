---
name: ux-audit-sito
description: "Audit UX di un sito che vende o di un sito di servizi, pagina per pagina, con il metodo dell'agenzia: checklist per sezione (tutto il sito, home, categoria e ricerca, scheda prodotto, carrello, checkout, conferma d'ordine, accessibilità, velocità e tecnica; per i servizi pagina servizio, preventivo e contatti), stato di ogni punto, gravità da 0 a 4, priorità e intervento. Attivala su: fammi un audit, controlla la mia home, analizza la scheda prodotto, cosa non va nel checkout, check-up del sito, revisione UX, controlla questa pagina, cosa non funziona. Usala quando senti: guarda il sito come un cliente, voglio una lista di cose da sistemare, prima del restyling dimmi cosa tenere. Per leggere i dati del sito e scegliere le priorità usa ux-presentare-i-dati, per i concorrenti ux-confronto-concorrenti, per la nuova struttura di una pagina ux-struttura-pagina."
---

# Audit UX del sito

Un audit guarda il sito come lo usa un cliente e restituisce, per ogni punto controllato, uno stato, una gravità, la prova e l'intervento. Il metodo viene dagli audit dell'agenzia: una checklist per sezione del sito, valutata punto per punto, con la scala di gravità di Nielsen e una priorità.

## Cosa puoi verificare da qui

- **Con gli screenshot** (telefono prima, poi computer se serve): primo schermo, gerarchia, bottoni, prezzi, immagini, segnali di fiducia, banner e finestre all'arrivo, barre fisse.
- **Leggendo l'HTML o il testo della pagina**: titoli, testi, campi dei moduli, link del menu e del piè di pagina, title e H1, immagini senza testo alternativo.
- **Con i dati del sito, se ci sono**: audit precedenti, misure di velocità (PageSpeed Insights, Core Web Vitals), segnali di fiducia (spedizione, resi, pagamenti, recensioni, contatti), domande ricorrenti dei clienti (chat, email, assistenza), confronto con i concorrenti, mappa di calore (fin dove scorrono e cosa toccano i visitatori veri delle pagine chiave).
- **Non verificabile da qui**: comportamenti dopo un clic (menu a tendina, filtri, zoom, varianti), carrello con prodotti, checkout, pagina di conferma, email, navigazione da tastiera, lettori di schermo, link rotti oltre le pagine lette. Questi punti hanno stato «da verificare»: spiega al titolare come controllarli in due minuti dal suo telefono.

## Il metodo

1. **Perimetro**: quale pagina o sezione. In chat non si scaricano 150 punti: una sezione alla volta, partendo da quella più vicina all'acquisto o dove i dati segnalano problemi.
2. **Guarda la pagina**: una foto da telefono con una domanda generale («cosa vede chi entra, cosa è in evidenza, dov'è il bottone principale»), poi la lettura della pagina per testi e struttura.
3. **Apri la checklist della sezione** in `references/` e valuta ogni punto pertinente.
4. **Incrocia con i dati**: un problema già rilevato, una domanda ricorrente dei clienti o un gap con i concorrenti sullo stesso punto confermano il problema e alzano la priorità.
5. **Restituisci** il risultato nel formato qui sotto.

## Stato di un punto

- **Ok**: c'è ed è fatto bene. Nessuna azione.
- **Da sistemare**: manca o è fatto male. Serve una prova: un testo citato da la lettura della pagina o un dettaglio della foto. Senza prova non è «da sistemare».
- **Da verificare**: non si può controllare da qui, oppure le fonti si contraddicono.
- **Non applicabile**: non c'entra con questo sito (per esempio la guida alle taglie per chi vende arredamento).

## Gravità (scala di Nielsen)

- **0**: non è un problema.
- **1, estetico**: un difetto che non ostacola nessuno. Si sistema se avanza tempo.
- **2, minore**: può confondere o rallentare. Priorità bassa.
- **3, maggiore**: ostacola il completamento di un compito importante. Priorità alta.
- **4, critico**: blocca un compito fondamentale (comprare, pagare, chiedere un preventivo). Subito.

La **priorità** (alta, media, bassa) parte dalla gravità ma tiene conto di dove sta il punto nel percorso d'acquisto e di quanto costa sistemarlo: un difetto di gravità 2 che si risolve in dieci minuti sul bottone d'acquisto può passare davanti a un 3 che richiede di rifare il checkout. Dillo quando succede.

## Come restituirlo in chat

Per ogni pagina esaminata:
- in una frase, il giudizio complessivo;
- i 3 problemi più importanti, ciascuno con gravità, cosa hai visto, cosa fare;
- una o due cose che vanno bene, da tenere;
- al massimo 3 punti «da verificare» con il modo di controllarli.
Poi proponi la sezione successiva. Se il titolare vuole l'elenco completo, procedi una sezione alla volta.

## Regole

- Niente statistiche che non puoi citare con la fonte. Spiega il perché con il comportamento del cliente o con una legge UX (skill ux-leggi-*).
- Prezzi barrati solo se veri (prezzo più basso dei 30 giorni prima dello sconto, art. 17-bis Codice del consumo). Scarsità e conti alla rovescia solo se basati su dati reali (scorte vere, orario vero di spedizione).
- Se un consulente ha già dato un'indicazione sullo stesso punto, parti da quella.
- Per i siti di servizi usa `references/servizi.md` al posto di categoria, carrello e checkout.

## Checklist per sezione

- `references/tutto-il-sito.md`: intestazione, menu, ricerca, piè di pagina, grafica, testi, errori, fiducia, telefono.
- `references/home.md`
- `references/categoria-e-ricerca.md`: pagine di elenco, filtri, schede dei prodotti, ricerca interna.
- `references/scheda-prodotto.md`
- `references/carrello.md`
- `references/checkout.md`
- `references/conferma-ordine.md`
- `references/accessibilita.md`
- `references/velocita-e-tecnica.md`
- `references/servizi.md`: home, pagina servizio, preventivo, contatti, chi siamo.
