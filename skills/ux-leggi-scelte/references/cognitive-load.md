# Carico cognitivo (Cognitive Load)
Fonte: https://lawsofux.com/cognitive-load/: concetto riscritto, non tradotto.
Origine: teoria di John Sweller, fine anni Ottanta (pubblicazione del 1988), sviluppando gli studi di George Miller.

## In una frase
È la fatica mentale che serve per capire e usare una pagina: quando è troppa, il cliente si perde, salta dettagli e si stanca.

## Perché conta in un sito che vende
Comprare richiede già attenzione: scegliere, confrontare, ricordare la taglia, inserire i dati. Ogni elemento che non aiuta (banner, popup, testi inutili, animazioni) ruba energia a queste decisioni. C'è una fatica necessaria, quella di capire il prodotto e decidere, e una fatica inutile, creata dal design. La seconda va tolta.

## Dove si vede
- Home affollata di blocchi e offerte.
- Popup all'ingresso (cookie, newsletter, sconto) uno sopra l'altro.
- Scheda prodotto con tutte le informazioni sullo stesso piano.
- Checkout con distrazioni: menu completo, banner, link che portano fuori.
- Moduli e richieste di preventivo che chiedono dati non necessari.
- Chat con risposte troppo lunghe.

## Come si controlla
- Screenshot (telefono e computer): quanti elementi competono nella prima schermata; popup e barre sovrapposte su mobile; checkout pulito; testi piccoli o poco contrastati; caroselli che si muovono da soli.
- HTML e testo: numero di campi nei moduli e quali sono obbligatori; menu e link esterni presenti nel checkout; etichette dei campi chiare.
- Dati del sito: mappa di calore (clic su elementi non cliccabili, abbandono nelle prime parti della pagina); velocità (pagine appesantite da script e animazioni); domande in chat su cose spiegate in modo confuso; audit periodici dell'esperienza d'acquisto.

## Segnali di problema
- Due o tre popup prima di vedere il prodotto.
- Checkout con menu completo, banner promozionali e link esterni.
- Modulo di preventivo con molti campi obbligatori non indispensabili.
- Caroselli che cambiano mentre il cliente legge.
- Il cliente deve ricordare un dato da una pagina precedente (per esempio un codice o una misura).

## Cosa consigliare
1. Ridurre i popup a uno solo, e non appena si entra.
2. Nel checkout togliere tutto ciò che non serve a pagare.
3. Chiedere solo i dati indispensabili; gli altri facoltativi o più avanti.
4. Dare una gerarchia chiara: un'informazione principale per blocco, il resto in secondo piano.
5. Mostrare le informazioni quando servono invece di farle ricordare (riepilogo dell'ordine sempre visibile).
6. Fermare caroselli e animazioni automatiche.

## Come spiegarlo al titolare
Ogni cosa in più sulla pagina è come una persona che parla al cliente mentre sceglie. Se alla cassa tre commessi propongono offerte diverse nello stesso momento, il cliente si confonde e magari lascia il cestino.

## Limiti
Ridurre il carico non vuol dire togliere informazioni utili: un prodotto tecnico ha bisogno di dettagli, basta ordinarli. La fatica necessaria (confrontare, scegliere) non si elimina, si accompagna. Nascondere costi o condizioni "per semplificare" è un pattern ingannevole.

## Approfondimento: Principi per ridurre il carico cognitivo (Design Principles for Reducing Cognitive Load)
Fonte: https://lawsofux.com/articles/2015/design-principles-for-reducing-cognitive-load/: idee riscritte, non tradotte.

### Idee chiave
- Ogni visita a un sito è un piccolo apprendimento: il cervello impara come funziona la pagina e intanto deve ricordare perché è arrivato lì. Questo sforzo si chiama carico cognitivo.
- La memoria di lavoro è limitata. Se riceve troppo, la persona rallenta o abbandona.
- Le cause principali sono tre: troppe scelte, troppo ragionamento richiesto, poca chiarezza.
- Togliere ciò che non serve: colori in eccesso, immagini, decorazioni, impaginazioni senza valore. Ma la semplicità non deve costare chiarezza.
- Usare schemi che le persone conoscono già, così c'è meno da imparare.
- Togliere compiti inutili: leggere, ricordare, decidere. Si può usare un valore predefinito modificabile, riusare dati già inseriti, anticipare ciò che servirà.
- Ridurre le scelte in ogni momento, soprattutto nel menu, nei moduli e nei menu a tendina, per evitare la paralisi da troppe opzioni.
- Mostrare le opzioni tutte insieme. Se una parte è nascosta, la persona crede che quelle visibili siano tutte e non trova le altre.
- Un testo deve essere non solo leggibile, ma piacevole da leggere: carattere adatto, impaginazione che non si fa notare.
- Icone con cautela. L'articolo rimanda a ricerche del Nielsen Norman Group sull'usabilità delle icone: molte si ricordano a fatica e chiedono sforzo per essere interpretate. Funzionano da sole solo le poche universali (stampa, chiudi, riproduci o pausa, rispondi, condividi). Le altre vanno accompagnate da un'etichetta di testo.

### Come usarlo in un audit
Con lo screenshot:
- Icone senza testo nell'intestazione o nel menu. Il cliente capisce cosa fanno senza provarle?
- Slider in home che cambiano da soli, troppi colori o stili di pulsante diversi.
- Testo piccolo, poco contrasto, righe troppo lunghe nelle descrizioni.
- Varianti di prodotto (colori, taglie, formati) mostrate tutte o in parte nascoste?
- Il modulo di preventivo chiede di scegliere tra troppe opzioni in un colpo solo?

Con l'HTML:
- Pulsanti con solo un'icona e senza testo né `aria-label`.
- Menu a tendina con moltissime opzioni dove bastava una scelta visibile o una ricerca.
- Campi senza valore predefinito dove potrebbe esserci (paese, spedizione standard, quantità 1).
- Campi senza `autocomplete`: il cliente deve riscrivere dati che il browser conosce.
- Caroselli con avvio automatico.

Con i dati del negozio:
- Abbandoni nei moduli e nel checkout.
- Domande in chat su informazioni già presenti nella pagina: segno di poca chiarezza.
- Mappa di calore: clic ripetuti su icone ambigue.

Cosa consigliare:
- Etichetta di testo accanto alle icone non universali.
- Preselezionare le scelte più comuni, lasciandole modificabili.
- Mostrare tutte le varianti insieme.
- Fermare gli slider automatici o sostituirli con un'immagine e un messaggio.
- Testi più leggibili, con paragrafi brevi.

Frase per il titolare: "Meno il cliente deve pensare a come si usa il sito, più energia gli resta per scegliere e comprare."
