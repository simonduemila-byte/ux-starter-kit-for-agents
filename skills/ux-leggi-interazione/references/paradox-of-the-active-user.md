# Paradosso dell'utente attivo (Paradox of the Active User)
Fonte: https://lawsofux.com/paradox-of-the-active-user/: concetto riscritto, non tradotto.
Origine: Mary Beth Rosson e John Carroll, 1987.

## In una frase
Le persone non leggono le istruzioni: iniziano subito a usare le cose, anche a costo di sbagliare.

## Perché conta in un sito che vende
Il cliente vuole comprare, non imparare come si compra. Non leggerà la pagina "Guida all'acquisto", la tabella taglie in un'altra pagina o le condizioni prima di aggiungere al carrello. Imparare gli farebbe risparmiare tempo dopo, ma ha fretta adesso: è questo il paradosso. Quindi l'aiuto deve stare esattamente dove serve, nel momento in cui serve.

## Dove si vede
- Scheda prodotto: guida alle taglie accanto alla scelta della taglia, non in una pagina a parte.
- Moduli: spiegazione breve accanto ai campi dubbi ("perché chiediamo il telefono").
- Checkout: costi e tempi spiegati nel punto in cui compaiono.
- Configuratori e prodotti su misura.
- Siti di servizi: richiesta di preventivo con esempi di cosa scrivere.
- Chat: aiuto pronto nella pagina in cui il cliente si trova.

## Come si controlla
- Screenshot (telefono e computer): l'aiuto è vicino all'azione (guida taglie accanto al selettore, suggerimenti nei campi)? Ci sono pagine "come ordinare" che fanno il lavoro che dovrebbe fare l'interfaccia?
- HTML e testo: esistenza di pagine guida separate; testi di aiuto nei moduli; messaggi di errore che spiegano come correggere.
- Dati del sito: domande in chat su come fare cose semplici ("come scelgo la taglia", "come applico il codice"), che indicano un aiuto assente al momento giusto; mappa di calore (quanti aprono la guida, quanti arrivano alla sezione d'aiuto in fondo alla pagina).

## Segnali di problema
- Tabella taglie solo in una pagina separata.
- Pagina "come ordinare" lunga, che nessuno visita.
- Campi del modulo senza esempi del formato richiesto.
- Errori che dicono solo "campo non valido".
- Domande ripetute in chat su passaggi che il sito dà per scontati.

## Cosa consigliare
1. Portare l'aiuto accanto all'azione: guida taglie vicino al selettore, spiegazioni brevi vicino ai campi.
2. Scrivere messaggi di errore che dicono come correggere.
3. Mettere esempi nei campi dei moduli (formato del telefono, cosa scrivere nella richiesta).
4. Usare la chat come aiuto contestuale, che sa in che pagina si trova il cliente.
5. Ridurre le pagine guida a un riferimento secondario, non al passaggio obbligato.

## Come spiegarlo al titolare
Il cliente è come chi monta un mobile senza leggere il libretto: prova subito. Invece di sperare che legga le istruzioni, metti il consiglio giusto proprio dove sta per sbagliare, per esempio la guida alle taglie accanto alla scelta della taglia.

## Limiti
Non vuol dire riempire la pagina di fumetti e avvisi: troppi aiuti diventano rumore. Le guide complete restano utili per chi le cerca. Spostare informazioni importanti (costi, vincoli) solo in pagine che si sa che nessuno legge è un pattern ingannevole.

## Approfondimento: Accoglienza per chi vuole fare subito (Onboarding for Active Users)
Fonte: https://lawsofux.com/articles/2024/onboarding-for-active-users/: idee riscritte, non tradotte.

### Idee chiave
- Il paradosso dell'utente attivo: le persone non leggono le istruzioni, iniziano subito a usare il prodotto, anche a costo di sbagliare. L'hanno descritto Carroll e Rosson nel 1987 (nel volume "Interfacing Thought", MIT Press).
- Oggi i manuali quasi non esistono più, ma il comportamento si vede ancora al primo contatto con un prodotto nuovo.
- I tour guidati a schermate in sequenza sono molto diffusi. Quasi nessuno li legge e intanto bloccano chi vuole fare subito.
- Chi arriva ha un compito immediato. Non vuole studiare come funziona il sito prima di poterlo usare.
- L'aiuto va messo dentro l'esperienza, nel punto in cui serve. Un suggerimento breve accanto al comando aiuta a scoprire le cose al momento giusto, con poco disturbo.
- Accoglienza progressiva: all'inizio si mostra poco, poi si aggiungono funzioni man mano che la persona prende confidenza. L'esempio citato è un'app di messaggi che all'inizio lasciava visibile solo il campo per scrivere e insegnava il resto con un assistente automatico.
- Una lista di primi passi da spuntare, consultabile quando si vuole, guida senza obbligare.
- Non bisogna progettare per un utente ideale e razionale: le persone reali non si comportano così.

### Come usarlo in un audit
Un negozio non è un software, ma il primo ingresso funziona allo stesso modo: chi arriva vuole vedere subito prodotti o servizi.

Con lo screenshot:
- Al primo caricamento, quanti strati coprono la pagina (popup sconto, iscrizione alla newsletter, guida a passi, banner)? Il cliente vede un prodotto prima di dover chiudere qualcosa?
- L'aiuto è vicino al dubbio? Guida alle taglie accanto alla scelta della taglia, tempi di spedizione e resi vicino al pulsante d'acquisto, spiegazione breve accanto ai campi del modulo di preventivo.
- Nei siti di servizi: c'è una pagina "come funziona" obbligata da leggere prima di poter chiedere un preventivo?

Con l'HTML:
- Finestre modali o script di tour che partono al caricamento.
- Campi del modulo che usano solo il testo segnaposto come spiegazione: sparisce appena si scrive.
- Testi di aiuto collegati al campo (per esempio con `aria-describedby`) o assenti.

Con i dati del negozio:
- Domande in chat che si ripetono sulla stessa pagina indicano un aiuto mancante proprio lì.
- Uscite alte dalla pagina d'ingresso quando c'è un popup immediato.
- Nei moduli a più passi, il passo in cui le persone abbandonano.

Cosa consigliare:
- Togliere o ritardare i popup all'ingresso. Prima il prodotto, poi le proposte.
- Spostare le spiegazioni accanto al punto in cui servono, brevi.
- Per prodotti o servizi complessi (configuratori, preventivi), chiedere poche cose alla volta.
- La chat può fare da aiuto nel punto giusto, se risponde alle domande che il cliente si fa su quella pagina.

Frase per il titolare: "Il cliente non legge le istruzioni. Gli serve una risposta nel momento esatto in cui ha il dubbio."
