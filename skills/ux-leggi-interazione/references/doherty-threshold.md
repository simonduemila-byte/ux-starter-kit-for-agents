# Soglia di Doherty (Doherty Threshold)
Fonte: https://lawsofux.com/doherty-threshold/: concetto riscritto, non tradotto.
Origine: Walter J. Doherty e Ahrvind J. Thadani, IBM Systems Journal, 1982. Fissarono a 400 millisecondi il tempo di risposta del computer, contro i 2 secondi accettati prima.

## In una frase
Quando il sito risponde quasi subito (entro circa 400 millisecondi) il cliente resta concentrato; quando lo fa aspettare senza dare segnali, perde il filo.

## Perché conta in un sito che vende
Ogni attesa muta fa nascere un dubbio: "ha funzionato?". Il cliente clicca di nuovo, aggiunge due volte al carrello o se ne va. Non sempre si può essere veloci, ma si può sempre rispondere subito con un segnale: il bottone che cambia, un caricamento visibile, una barra di avanzamento. Anche così l'attesa pesa meno.

## Dove si vede
- Apertura di home, categoria e scheda prodotto.
- Aggiunta al carrello, cambio variante, filtri, ricerca.
- Pagamento e conferma dell'ordine.
- Siti di servizi: invio del modulo di preventivo o di contatto.
- Chat: indicatore che la risposta sta arrivando.

## Come si controlla
- Screenshot (telefono e computer): non misura i tempi, ma mostra se esistono indicatori di caricamento e segnaposto, e se la pagina è ancora vuota o incompleta al momento della foto.
- HTML e testo: immagini molto pesanti, molti script di terze parti, caratteri esterni, immagini senza dimensioni dichiarate (fanno saltare la pagina).
- Dati del sito: velocità (Lighthouse e Core Web Vitals) per tempo di comparsa del contenuto principale, reattività al tocco e stabilità della pagina, separando desktop e mobile. Mappa di calore: clic ripetuti sullo stesso bottone, segno di una risposta lenta o assente. Domande in chat come "ho ordinato due volte?" o "il pagamento è andato?".

## Segnali di problema
- Bottone "Aggiungi al carrello" che non cambia aspetto dopo il clic.
- Filtri che ricaricano tutta la pagina con lunga attesa.
- Pagina di pagamento che resta bianca a lungo.
- Valori di reattività scarsi nei Core Web Vitals, soprattutto su mobile.
- Clic ripetuti sullo stesso elemento nella mappa di calore.

## Cosa consigliare
1. Dare un segnale immediato a ogni azione: bottone che cambia stato, messaggio "aggiunto", carrello che si aggiorna.
2. Alleggerire le pagine: immagini compresse, meno script di terze parti.
3. Per le attese lunghe (pagamento, invio del preventivo) mostrare un indicatore di avanzamento e un messaggio chiaro.
4. Mostrare subito la struttura della pagina mentre il resto si carica.
5. Nella chat far vedere che la risposta sta arrivando.

## Come spiegarlo al titolare
È come al bancone: se il commesso dice "un attimo, controllo in magazzino", il cliente aspetta tranquillo. Se lo guarda senza dire niente, dopo pochi secondi pensa di non essere stato sentito. Il sito deve sempre far capire che ha ricevuto il clic.

## Limiti
La soglia riguarda la risposta a un'azione, non il caricamento completo di ogni pagina. Le animazioni aiutano solo se brevi: un'animazione lunga diventa un'altra attesa. La fonte nota che un'attesa voluta può far sembrare un'operazione più accurata: rallentare apposta per dare un'impressione falsa di controllo o di valore è un trucco da evitare.
