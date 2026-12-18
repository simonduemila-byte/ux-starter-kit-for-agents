---
name: form-cro
description: "Migliorare i moduli di un sito: richiesta di preventivo, contatti, iscrizione alla newsletter, registrazione, checkout. Numero e ordine dei campi, etichette, obbligatori e facoltativi, errori, moduli a più passi, telefono e dati sensibili, tastiera giusta da telefono, bottone di invio, cosa succede dopo. Attivala su: il modulo è lungo, nessuno compila il modulo, il preventivo non arriva, troppi campi, il checkout è lungo, togliamo campi, che campi metto, il form non converte. Usala quando senti: la gente inizia a compilare e poi lascia, mi arrivano richieste incomplete, devo chiedere la partita IVA. Per la pagina intorno al modulo usa page-cro, per l'elenco completo dei punti del checkout ux-audit-sito."
---

# Moduli che vengono compilati

Ogni campo è un piccolo costo per chi compila. Un modulo funziona quando chiede solo quello che serve adesso, in un ordine naturale, e non fa mai perdere quello che si è già scritto.

## Prima di analizzare

- **Che modulo è e a cosa serve**: preventivo, contatto, newsletter, registrazione, checkout. Cosa succede dopo l'invio e chi usa davvero ogni dato.
- **Guardalo**: l'HTML riporta i campi del modulo (quanti, quali hanno `required`), uno screenshot da telefono mostra come appare e se il bottone di invio si vede. I comportamenti (errori, validazione, tastiera) si verificano a mano: chiedi al titolare di provarlo dal telefono.
- **Problemi tipici da cercare**: checkout con troppi campi, modulo di richiesta troppo lungo, domande che scoraggiano (budget, allegati), campi obbligatori e facoltativi non distinti, partita IVA o codice fiscale obbligatori per tutti.

## Quanti campi

- **Primo contatto o preventivo**: 3-5 campi bastano (nome, come ricontattarti, descrizione della richiesta). Oltre 6 è lungo.
- **Checkout**: un buon checkout sta in circa 7-8 campi da compilare, 12-14 elementi in tutto contando caselle e scelte (Baymard).
- Per ogni campo chiediti: serve davvero prima di poter aiutare il cliente? si può ricavare in altro modo? si può chiedere dopo?

## Campo per campo

- **Nome**: un solo campo «Nome e cognome», salvo che servano separati.
- **Email**: un solo campo, niente «ripeti l'email»; suggerimento se il dominio sembra sbagliato (gmial.com); tastiera email da telefono.
- **Telefono**: facoltativo se possibile; se serve, scrivi accanto perché («per accordarci sulla consegna»). Molti non lo danno volentieri a un negozio online.
- **Partita IVA e codice fiscale**: solo per chi chiede fattura o è un'azienda, dietro una casella «Mi serve la fattura».
- **Indirizzo**: autocompilazione attiva, «Presso / interno» e «Codice sconto» dietro un link, fatturazione uguale alla spedizione già spuntata.
- **Messaggio libero**: facoltativo nei moduli di contatto, con un esempio di cosa scrivere.
- **Menu a tendina**: con meno di 5 opzioni meglio scelte visibili; con tante opzioni, con la ricerca.
- **Budget o allegati obbligatori** nei preventivi: scoraggiano. Meglio facoltativi o chiesti dopo.

## Forma del modulo

- **Etichette sempre visibili** sopra il campo; il testo segnaposto è un esempio, non l'etichetta, perché sparisce mentre si scrive.
- **Obbligatori e facoltativi distinti**: asterisco prima dell'etichetta degli obbligatori, «facoltativo» accanto agli altri.
- **Una colonna sola**, soprattutto da telefono; due campi sulla stessa riga solo se brevi e collegati (CAP e città).
- **Ordine naturale**: prima i campi facili, poi quelli che richiedono impegno, alla fine quelli delicati.
- **Campi e bottoni toccabili** (almeno 44 px) e **tastiera giusta** (email, numeri, telefono).
- **Bottone di invio che dice cosa succede** («Richiedi il preventivo gratuito», «Paga 49,90 €»), non «Invia».

## Errori

- Segnalati **campo per campo**, quando si esce dal campo e non a ogni lettera, con un testo che spiega cosa correggere e non solo il bordo rosso.
- **Mai perdere i dati** già scritti dopo un errore o un ricaricamento.

## Moduli a più passi

Utili oltre 5-6 campi o quando le domande si dividono in temi (preventivi complessi, configuratori): un tema per passo, indicatore «passo 2 di 3», si può tornare indietro, i dati restano salvati. Si comincia con le domande facili e si chiude con quelle delicate.

## Dopo l'invio

Un messaggio chiaro che conferma l'invio e dice cosa succede ora e entro quando («ti rispondiamo entro un giorno lavorativo»), meglio con una email di riepilogo.

## Come restituirlo in chat

I campi da togliere o rendere facoltativi, con il motivo; poi i due o tre cambiamenti di forma più utili; poi cosa verificare a mano dal telefono. Niente tabelle, elenchi brevi.
