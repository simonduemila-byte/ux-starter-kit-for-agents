# Legge di Tesler (Tesler's Law)
Fonte: https://lawsofux.com/teslers-law/: concetto riscritto, non tradotto.
Origine: Larry Tesler, a metà anni Ottanta allo Xerox PARC. Detta anche "legge di conservazione della complessità".

## In una frase
Ogni processo ha una parte di complessità che non si può eliminare: la domanda è solo chi se la prende, il sistema o il cliente.

## Perché conta in un sito che vende
Comprare o chiedere un preventivo comporta sempre qualcosa di complicato: calcolare la spedizione, scegliere la misura giusta, inserire un indirizzo, capire quanto costa un lavoro. Se il sito non se ne occupa, la fatica ricade sul cliente, che deve fare conti, cercare informazioni o indovinare. Ogni lavoro che il sito fa al posto suo è una ragione in meno per abbandonare.

## Dove si vede
- Spedizione: costo calcolato in anticipo dal sito o scoperto solo alla fine.
- Indirizzo: completamento automatico, CAP che suggerisce la città.
- Taglie e misure: consiglio della taglia o tabelle da interpretare da soli.
- Prezzi: IVA e costi già inclusi o da calcolare.
- Siti di servizi: stima del prezzo già nella pagina o preventivo a scatola chiusa.
- Chat: risposte che risolvono invece di rimandare a una pagina.

## Come si controlla
- Screenshot (telefono e computer): costi di spedizione visibili prima del checkout; consigli sulla taglia; prezzo indicativo dei servizi; istruzioni che chiedono al cliente di calcolare qualcosa.
- HTML e testo: testi che scaricano lavoro sul cliente ("calcola il costo in base al peso", "consulta la tabella"); campi che il sistema potrebbe riempire da solo.
- Dati del sito: domande in chat su costi, misure e tempi (indicano complessità lasciata al cliente); audit periodici dell'esperienza d'acquisto; confronto con i concorrenti (chi calcola già spedizione o stima del prezzo).

## Segnali di problema
- Costo di spedizione scoperto solo all'ultimo passaggio.
- Tabelle taglie complicate, senza consiglio.
- Prezzi "IVA esclusa" in un negozio per privati.
- Pagina servizio senza alcuna indicazione di prezzo o di tempi.
- Molte domande ripetute in chat sugli stessi calcoli.

## Cosa consigliare
1. Mostrare subito costi di spedizione e tempi stimati, già nella scheda prodotto o nel carrello.
2. Riempire in automatico ciò che si può (città dal CAP, dati salvati).
3. Offrire un consiglio sulla taglia o una guida semplice accanto al selettore.
4. Nei servizi, dare una fascia di prezzo o un esempio di costo.
5. Far rispondere la chat in modo completo alle domande più frequenti.

## Come spiegarlo al titolare
Qualcuno deve fare i conti della spedizione: o li fa il sito, o li fa il cliente. Se li lasci al cliente, molti si stancano prima di arrivare alla cassa. Meglio che la fatica la faccia il sito, una volta per tutti.

## Limiti
Non tutta la complessità va nascosta: il cliente deve poter controllare le scelte importanti. La fonte ricorda di non progettare per un cliente ideale e razionale: le persone reali sbagliano e vanno di fretta. Semplificare nascondendo costi o condizioni non è togliere complessità, è un pattern ingannevole.

## Approfondimento: Legge di Tesler (Tesler's Law)
Fonte: https://lawsofux.com/articles/2024/teslers-law/: idee riscritte, non tradotte.

### Idee chiave
- È un estratto della seconda edizione del libro "Laws of UX". Ogni processo ha una parte di complessità che non si può eliminare. Si può solo spostare: o la porta il cliente, o chi progetta e sviluppa il sito.
- Il compito di chi progetta è prendersi quel peso il più possibile, così il cliente fa meno fatica.
- Attenzione però a non semplificare troppo: se l'interfaccia diventa astratta, il cliente non capisce più cosa sta facendo.
- Origine: Larry Tesler, informatico a Xerox PARC a metà anni Ottanta, poi in Apple. Il libro riporta, tramite Dan Saffer ("Designing for Interaction", 2006), il suo ragionamento: se milioni di persone perdono un minuto al giorno per una complessità che un tecnico toglierebbe in una settimana, si punisce chi usa per semplificare il lavoro di chi costruisce.
- Bias della complessità: tendiamo a preferire soluzioni complicate perché sembrano più intelligenti. Il libro cita uno studio di Farris e Revlin (1989, Memory & Cognition): la regola da scoprire era "tre numeri in salita", ma quasi tutti ipotizzavano regole più complicate. Se ci si ritrova a preferire la strada complessa, forse non si è capito bene il problema.
- Esempi pratici: l'email che compila da sola il mittente e suggerisce il destinatario; nel checkout l'opzione "indirizzo di spedizione uguale a quello di fatturazione"; il pagamento con portafoglio digitale che evita di riscrivere i dati; i negozi fisici senza casse. In tutti la fatica passa dal cliente a chi ha costruito il servizio.
- Con l'IA si passa dai comandi alle intenzioni: la persona descrive in parole sue il risultato che vuole. Questo abbassa la soglia di competenza richiesta.
- Due strumenti per gestire la complessità che resta: aiuto nel contesto (per il paradosso dell'utente attivo) e divulgazione progressiva, cioè mostrare l'essenziale e tenere il resto a portata di clic (menu a tendina, sezioni che si aprono).

### Come usarlo in un audit
Con lo screenshot:
- Checkout e modulo di preventivo: quanti campi? Ci sono campi che il sito potrebbe compilare da solo o dedurre?
- L'opzione "spedizione uguale a fatturazione" c'è ed è già attiva?
- Ci sono metodi di pagamento rapidi che evitano di inserire tutti i dati della carta?
- Il menu mostra l'essenziale e apre i sottomenu solo quando servono, o espone tutto insieme?

Con l'HTML:
- I campi hanno l'attributo `autocomplete` corretto (nome, email, telefono, indirizzo, CAP)? Senza, il browser non può aiutare.
- I campi usano il tipo giusto (`type="email"`, `type="tel"`, `inputmode="numeric"`) così sul telefono compare la tastiera adatta?
- Quanti campi hanno `required`? Ognuno è davvero necessario?
- Informazioni importanti nascoste in sezioni chiuse (costi di spedizione, tempi, resi) che invece servono per decidere?

Con i dati del negozio:
- Abbandoni nel checkout o nel modulo di richiesta.
- Domande in chat su cose che il sito potrebbe dire da solo (costi di spedizione, tempi, disponibilità): è complessità lasciata al cliente.

Cosa consigliare:
- Precompilare, ricordare i dati dei clienti che tornano, offrire pagamenti rapidi.
- Togliere i campi non necessari, ma non nascondere le informazioni che servono per scegliere.
- Nei siti di servizi, chiedere i dettagli tecnici dopo il primo contatto, non tutti nel primo modulo.

Frase per il titolare: "Ogni campo che il cliente deve scrivere è lavoro che gli chiediamo. Se il sito può farlo al posto suo, lo faccia."
