# Legge di Jakob (Jakob's Law)
Fonte: https://lawsofux.com/jakobs-law/: concetto riscritto, non tradotto.
Origine: Jakob Nielsen, cofondatore del Nielsen Norman Group.

## In una frase
Le persone passano la maggior parte del tempo su altri siti, quindi si aspettano che anche il tuo funzioni come quelli che già conoscono.

## Perché conta in un sito che vende
Il cliente arriva con abitudini precise: il carrello in alto a destra, il logo che riporta alla home, la lente per cercare, il checkout in pochi passaggi. Se il sito rispetta queste abitudini, il cliente pensa al prodotto. Se le cambia per essere originale, deve prima capire come funziona, e molti non ne hanno voglia.

## Dove si vede
- Intestazione: posizione di logo, ricerca, carrello, account.
- Icone: carrello, cuore per i preferiti, menu a tre linee su mobile.
- Scheda prodotto: foto, prezzo e bottone dove il cliente li cerca.
- Checkout e moduli: campi standard con etichette chiare.
- Fondo pagina con spedizioni, resi, condizioni, privacy, contatti.
- Siti di servizi: pagina contatti e richiesta di preventivo facili da trovare.

## Come si controlla
- Screenshot (telefono e computer): elementi nei posti attesi; icone comprensibili; bottoni che sembrano bottoni e link che sembrano link; fondo pagina con le voci abituali.
- HTML e testo: esistenza delle pagine che il cliente si aspetta (spedizioni, resi, contatti, condizioni, privacy); campi dei moduli con il tipo giusto (email, telefono, indirizzo) e completamento automatico.
- Dati del sito: confronto con i concorrenti (come sono fatti i siti dello stesso settore); mappa di calore (clic su cose che sembrano cliccabili ma non lo sono, clic nei posti abituali dove non c'è niente); domande in chat come "dove trovo il carrello".

## Segnali di problema
- Carrello o ricerca in posizioni insolite o nascosti.
- Icone inventate senza etichetta.
- Navigazione "creativa" che non si capisce al primo colpo.
- Testi che sembrano link ma non lo sono, o link che non si riconoscono.
- Mancano le pagine resi o spedizioni.

## Cosa consigliare
1. Rimettere gli elementi chiave dove il cliente li cerca: logo, ricerca, carrello, account.
2. Usare icone conosciute, con etichetta se c'è il dubbio.
3. Seguire la struttura abituale del settore per scheda prodotto e checkout.
4. Distinguersi con prodotti, foto, testi e servizio, non con la navigazione.
5. Quando si cambia molto il sito, farlo per gradi e spiegare le novità ai clienti abituali.

## Come spiegarlo al titolare
In tutti i supermercati la cassa è all'uscita. Se nel tuo fosse in mezzo agli scaffali, i clienti girerebbero confusi. Sul sito vale lo stesso: il carrello in alto a destra non è noioso, è dove la gente lo cerca.

## Limiti
Non vuol dire copiare i concorrenti in tutto: le convenzioni contano nelle funzioni di base, non nello stile o nell'offerta. Le abitudini cambiano nel tempo e tra settori: guardare i siti simili, non un modello unico. Sfruttare un'abitudine per ingannare (un bottone che sembra "continua" ma iscrive alla newsletter) è un pattern ingannevole.

## Approfondimento: Familiare o nuovo (Familiar vs Novel)
Fonte: https://lawsofux.com/articles/2024/familiar-vs-novel/: idee riscritte, non tradotte.

### Idee chiave
- Chi arriva sul sito porta con sé le abitudini prese su altri siti. Se trova le cose dove se le aspetta, non deve imparare nulla e pensa solo a cosa comprare o chiedere.
- I negozi online si somigliano molto, e l'articolo lo indica come un vantaggio: il cliente si concentra sui prodotti, non su come funziona la pagina.
- Un'interfaccia familiare "passa in secondo piano". Il cliente non la nota e arriva in fondo al compito senza attriti. L'articolo collega questo a più vendite, più iscrizioni, più conversioni, senza dare numeri.
- La novità ha senso in tre casi: per distinguersi dai concorrenti, per proporre una tecnologia che cambia il modo di fare una cosa, per offrire un'esperienza di scoperta o di sorpresa (per esempio un racconto che si svela scorrendo).
- Anche in quei casi la novità non deve costare facilità d'uso. Se un'idea originale rende più difficile completare un compito, va ripensata.
- Qualunque strada si scelga, va verificata con ricerche e prove su persone vere del pubblico a cui ci si rivolge.

### Come usarlo in un audit
Con lo screenshot:
- Logo, menu, ricerca, account e carrello sono nei posti abituali? Di solito logo in alto a sinistra che porta alla home, carrello e account in alto a destra.
- Il pulsante d'acquisto o di richiesta preventivo sembra un pulsante (colore pieno, testo chiaro), o si confonde con la grafica?
- Animazioni, effetti di scorrimento o layout insoliti coprono prezzo, disponibilità o pulsante?

Con l'HTML:
- Il menu è fatto di link testuali dentro `<nav>`, o è solo un'icona senza etichetta?
- Comandi standard (menu a tendina, caselle, pulsanti) sono rifatti con `div` e script? Spesso perdono comportamenti che il cliente si aspetta, come l'uso da tastiera o il tocco preciso su mobile.
- Il link al carrello è presente su tutte le pagine?

Con i dati del negozio:
- Domande ripetute in chat del tipo "dove trovo..." o "come faccio a..." indicano elementi messi in un posto insolito.
- Mappa di calore: clic su elementi che non sono cliccabili, oppure nessun clic su comandi spostati in posti originali.
- Se c'è stato un restyling, confrontare richieste e ordini prima e dopo.

Cosa consigliare:
- Nelle pagine che portano incassi (scheda prodotto, carrello, checkout, modulo di preventivo) seguire le convenzioni.
- L'originalità mettiamola nel tono, nelle foto, nel racconto del marchio, nelle pagine "chi siamo" o nelle vetrine di ispirazione.
- Prima di un cambio forte, provarlo su poche pagine e guardare se le richieste o gli ordini calano.

Frase per il titolare: "Il suo cliente ha già imparato a comprare su altri siti. Se qui trova tutto dove se lo aspetta, compra senza doverci pensare."
