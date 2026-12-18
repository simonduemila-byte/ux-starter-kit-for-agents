# Legge di Miller (Miller's Law)
Fonte: https://lawsofux.com/millers-law/: concetto riscritto, non tradotto.
Origine: George Miller, 1956, sul limite della memoria immediata a circa sette elementi.

## In una frase
Nella memoria a breve termine una persona tiene solo pochi elementi alla volta (circa sette, più o meno due), quindi le informazioni vanno organizzate in gruppi.

## Perché conta in un sito che vende
Il cliente che fa acquisti tiene a mente tante cose: la taglia, il prezzo visto altrove, le differenze tra due modelli, il codice sconto. Se il sito gli chiede di ricordare troppo, lui dimentica e sbaglia, oppure apre mille schede e si perde. Il punto non è rispettare un numero preciso, ma non far lavorare la memoria del cliente quando il sito può farlo al posto suo.

## Dove si vede
- Confronto tra prodotti: le differenze vanno messe una accanto all'altra, non lasciate alla memoria.
- Scheda prodotto: caratteristiche tecniche in elenchi brevi e divisi per gruppi.
- Carrello e checkout: riepilogo sempre visibile.
- Codici (sconto, ordine, numeri di telefono) mostrati in gruppi.
- Siti di servizi: pacchetti con caratteristiche confrontabili, preventivo diviso per voci.
- Chat: risposte con poche informazioni alla volta.

## Come si controlla
- Screenshot (telefono e computer): lunghi elenchi non divisi; mancanza di un riepilogo nel checkout; confronto tra prodotti affidato alla memoria (pagine diverse senza tabella).
- HTML e testo: lunghezza degli elenchi; caratteristiche raggruppate o messe tutte di fila; presenza di una funzione di confronto.
- Dati del sito: domande in chat che chiedono di ripetere informazioni ("qual era la differenza tra..."); mappa di calore (andirivieni tra pagine di prodotti simili); audit periodici dell'esperienza d'acquisto.

## Segnali di problema
- Elenco di molte caratteristiche tecniche senza gruppi né titoli.
- Checkout senza riepilogo dell'ordine visibile.
- Codice sconto mostrato in una pagina e chiesto in un'altra.
- Per confrontare due modelli bisogna aprire due pagine e ricordare tutto.
- Risposte della chat con molti dati diversi in un unico messaggio.

## Cosa consigliare
1. Raggruppare le informazioni in blocchi brevi con un titolo (vedi Chunking).
2. Tenere visibile il riepilogo dell'ordine durante tutto il checkout.
3. Offrire un confronto affiancato quando i prodotti o i pacchetti sono simili.
4. Applicare da solo il codice sconto o mostrarlo dove serve, senza farlo ricordare.
5. Nelle risposte della chat dare poche informazioni alla volta.

## Come spiegarlo al titolare
Il cliente non può tenere in testa dieci dettagli mentre sceglie. Se il sito glieli mette in fila e in gruppi, come il commesso che mette due modelli uno accanto all'altro sul bancone, decide più facilmente.

## Limiti
La fonte stessa avverte di non usare il "numero magico sette" per giustificare limiti inutili, come "al massimo sette voci di menu". La capacità cambia da persona a persona e dipende da quello che uno sa già. Il punto è organizzare e non far ricordare, non contare gli elementi.

## Approfondimento: La psicologia del design (The Psychology of Design)
Fonte: https://lawsofux.com/articles/2018/the-psychology-of-design/: idee riscritte, non tradotte.

### Idee chiave
- La psicologia serve a costruire siti che si adattano alle persone, invece di costringere le persone ad adattarsi al sito.
- Legge di Hick (Hick e Hyman, 1952): il tempo per decidere cresce con il numero e la complessità delle scelte. Esiste una formula, ma basta il concetto.
- Carico cognitivo: la memoria di lavoro ha poca capacità. Quando arrivano troppe informazioni si perdono dettagli, si sbaglia e ci si innervosisce.
- Esempi per Hick: i telecomandi "per i nonni" con i tasti inutili coperti dal nastro adesivo; il telecomando ridotto all'essenziale che sposta il resto nei menu dello schermo; l'accoglienza progressiva che mostra le funzioni una alla volta.
- Legge di Miller (George Miller, 1956): in media teniamo in mente circa 7 elementi, più o meno 2. Spesso viene fraintesa per imporre limiti inutili, come "massimo sette voci nel menu". Il punto vero è il chunking: raggruppare le informazioni in blocchi.
- Esempi di chunking: un numero di telefono diviso a gruppi si legge e si ricorda meglio; un testo con titoli e paragrafi corti si legge meglio di un muro di testo; una pagina a moduli distinti mostra cosa va insieme.
- Legge di Jakob (Jakob Nielsen, 2000): le persone passano la maggior parte del tempo su altri siti e si aspettano che il tuo funzioni allo stesso modo. Alla base ci sono i modelli mentali: l'idea che ci facciamo di come funziona una cosa.
- Se un prodotto familiare cambia di colpo, il modello mentale non torna più. L'articolo cita un'app sociale che nel 2018 cambiò l'impaginazione con forti proteste e utenti passati a un concorrente; e, al contrario, nuove versioni offerte prima come opzione, con anteprima e possibilità di tornare indietro.
- Nota etica: la stessa psicologia può aiutare o sfruttare. Bisogna allinearsi agli obiettivi e al benessere delle persone e non fermarsi ai dati d'uso: parlare con loro spiega il perché dei comportamenti.

### Come usarlo in un audit
Con lo screenshot:
- Quante scelte vede il cliente nella parte alta della home? Quanti pulsanti principali competono tra loro?
- Le descrizioni prodotto o servizio sono muri di testo, o hanno titoletti, elenchi e paragrafi brevi?
- La scheda prodotto è divisa in blocchi chiari (descrizione, misure, spedizione, recensioni)?
- Telefono, codici e prezzi sono scritti in modo facile da leggere?
- Un checkout lungo è diviso in passi con poche scelte ciascuno?

Con l'HTML:
- Quante voci ha il menu principale nel `<nav>`? Non contarle per la regola del sette: chiedersi se sono raggruppate in modo sensato.
- Le descrizioni usano titoli (`h2`, `h3`) ed elenchi (`ul`), o solo paragrafi lunghi?
- Il numero di telefono è un link `tel:` e si legge a gruppi?

Con i dati del negozio:
- Dopo un rifacimento del sito: calo di ordini o richieste, aumento di domande in chat del tipo "non trovo più...".
- Pagine molto viste ma poco scorse: forse troppa roba in alto.

Cosa consigliare:
- Ridurre le scelte nei punti di decisione, dividere i processi lunghi.
- Raggruppare i contenuti in blocchi con titoli chiari.
- Rispettare le abitudini del cliente; se si rifà il sito, cambiare per gradi e avvisare i clienti abituali.
- Non proporre leve che sfruttano il cliente contro il suo interesse.

Frase per il titolare: "Il suo cliente ha poca attenzione da spendere. Meno scelte e blocchi chiari gli fanno arrivare prima al pulsante."
