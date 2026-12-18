# Legge di Postel (Postel's Law)
Fonte: https://lawsofux.com/postels-law/: concetto riscritto, non tradotto.
Origine: Jon Postel, tra i pionieri di Internet, come regola per i protocolli di rete. Detta anche "principio di robustezza".

## In una frase
Sii tollerante con quello che ricevi e preciso con quello che dai: accetta i dati del cliente in tutte le forme ragionevoli e rispondi sempre in modo chiaro e affidabile.

## Perché conta in un sito che vende
Il cliente scrive il telefono con gli spazi, il CAP con uno spazio in fondo, cerca "scarpe running" invece di "calzature da corsa", incolla la carta con i trattini. Se il sito rifiuta tutto ciò che non è nel formato esatto, il cliente si blocca su errori che non capisce. Un sito tollerante interpreta, corregge da solo dove può e spiega con chiarezza quando serve una correzione.

## Dove si vede
- Moduli e checkout: telefono, CAP, indirizzo, numero della carta, date.
- Ricerca: errori di battitura, plurali, sinonimi, parole del cliente.
- Codici sconto: maiuscole e minuscole, spazi.
- Chat: domande scritte in modi diversi, con errori o in dialetto.
- Accesso da dispositivi, browser e connessioni diversi.
- Siti di servizi: richiesta di preventivo con testo libero.

## Come si controlla
- Screenshot (telefono e computer): esempi di formato nei campi; messaggi di errore chiari; pagina leggibile su entrambi i dispositivi.
- HTML e testo: regole troppo rigide sui campi (pattern, lunghezze fisse, caratteri vietati); limiti di caratteri inutili; campi data con un solo formato accettato; ricerca che non gestisce varianti (difficile da verificare senza provare).
- Dati del sito: domande in chat come "il sito non accetta il mio indirizzo" o "il codice non funziona"; ricerche dei clienti dalla chat con parole diverse dai nomi del catalogo; audit periodici dell'esperienza d'acquisto.

## Segnali di problema
- Telefono rifiutato perché contiene spazi o il prefisso.
- Codice sconto che non funziona se scritto in minuscolo.
- Ricerca senza risultati per un errore di battitura o un sinonimo comune.
- Messaggi d'errore generici ("dato non valido").
- Indirizzi esteri o con caratteri accentati rifiutati.

## Cosa consigliare
1. Accettare i formati comuni e ripulirli in automatico (spazi, trattini, maiuscole).
2. Rendere la ricerca tollerante a errori, plurali e sinonimi.
3. Scrivere messaggi d'errore precisi, che dicono cosa correggere.
4. Togliere i limiti inutili sui campi.
5. In uscita essere coerenti: prezzi, date e conferme sempre nello stesso formato chiaro.

## Come spiegarlo al titolare
Un buon commesso capisce il cliente anche se chiama il prodotto con un altro nome. Il sito deve fare lo stesso: se uno scrive il telefono con gli spazi, non deve sentirsi dire "errore", lo sistema il sito da solo.

## Limiti
Tollerare non vuol dire accettare tutto: i controlli di sicurezza e i dati davvero necessari restano. Se il sito interpreta un dato, deve far vedere come l'ha capito, per evitare errori silenziosi (per esempio un indirizzo corretto male).
