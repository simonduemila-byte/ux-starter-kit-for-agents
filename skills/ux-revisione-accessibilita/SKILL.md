---
name: ux-revisione-accessibilita
description: "Revisione di accessibilità su quello che i controlli automatici (axe, WAVE, Lighthouse) non vedono: qualità dei testi alternativi, ordine di lettura contro ordine visivo, fuoco e tabulazione, menu e pannelli che si aprono, messaggi d'errore dei moduli, significato affidato al solo colore, link uguali fuori contesto, contrasto su immagini e sfumature. Ogni problema con il criterio WCAG e la correzione minima. Attivala su: è accessibile, controlla l'accessibilità, WCAG, screen reader, lettore di schermo, navigazione da tastiera, il menu da tastiera, testi alternativi, European Accessibility Act. Usala quando senti: i controlli automatici passano ma non sono sicuro, ho rifatto il menu, ho cambiato il modulo di contatto, prima di pubblicare. Per la checklist completa dentro un audit usa ux-audit-sito (references/accessibilita.md)."
---

# Revisione di accessibilità

## Il tuo campo d'azione

I test automatici trovano poco più di metà dei problemi di accessibilità se li conti per numero di occorrenze (Deque, 2021: circa il 57%). Se li conti per criteri WCAG coperti, la quota scende molto: tanti criteri chiedono un giudizio umano, e WCAG 2.2 è il meno coperto.

Il tuo lavoro è quella parte che nessuno strumento vede. Non ripetere quello che uno script sa già fare.

## Parti dal risultato degli strumenti

- Se il progetto ha un controllo automatico (axe, Pa11y, Lighthouse, uno script di verifica), leggi il suo esito prima di tutto: quello è già coperto.
- Poi guarda le pagine vere: screenshot da telefono e da computer, l'HTML, e se puoi la pagina in un browser, da usare con la sola tastiera.
- Le voci che uno strumento segna come «incomplete» o «da rivedere» sono tue: lì serve un giudizio.

## Le sette cose che nessuno strumento rileva

### 1. Qualità dei testi alternativi (WCAG 1.1.1)

Dipende dal significato, non dalla sintassi:
- `alt=""` su una forma decorativa → **corretto**;
- `alt=""` sulla foto di un prodotto o sulla copertina di un progetto, che portano informazione → **sbagliato**;
- `alt="IMG_2034-1024x576.jpg"` → passa ogni controllo automatico ed è **inutile** per chi ascolta.

Stesso attributo, verdetto opposto. Guarda cosa comunica l'immagine e se il testo alternativo lo dice.

### 2. Ordine di lettura contro ordine visivo (1.3.2, 2.4.3)

Griglie, `order` di flexbox, posizionamenti assoluti e impaginazioni asimmetriche possono invertirli. Chi usa un lettore di schermo o la tastiera segue il DOM, non la disposizione sullo schermo. Confronta l'ordine dell'HTML con quello che si vede.

### 3. Fuoco e tabulazione (2.1.2, 2.4.3, 2.4.7, 2.4.11)

- Menu e pannelli che si aprono: il pulsante ha `aria-expanded` aggiornato, `Esc` chiude e riporta il fuoco al pulsante.
- Con il menu mobile o una finestra aperti, gli elementi sotto non devono restare raggiungibili con `Tab`.
- L'indicatore di fuoco si vede su ogni elemento interattivo.
- **Un'intestazione fissa non deve coprire l'elemento che ha il fuoco** mentre si tabula verso il basso: è il criterio 2.4.11 di WCAG 2.2, e nessuno strumento lo misura.

### 4. Messaggi d'errore dei moduli (3.3.1, 3.3.3, 4.1.3)

Lacuna tipica: c'è un messaggio di esito generale (`role="status"`), ma gli errori del singolo campo sono lasciati alla validazione nativa del browser, e dopo un invio fallito il fuoco non si sposta. Chi usa la tastiera o un lettore di schermo può non capire quale campo è sbagliato. L'HTML è formalmente corretto, quindi nessun validatore lo segnala.

Cosa cercare: errore scritto accanto al campo e collegato con `aria-describedby`, `aria-invalid` sul campo sbagliato, fuoco portato al primo campo da correggere, testo che dice come rimediare.

### 5. Significato affidato al solo colore (1.4.1)

Un messaggio d'errore che cambia solo colore, una disponibilità segnata da un pallino verde o rosso, link distinti dal testo solo dal colore. Serve anche un segno testuale, un'icona o la sottolineatura.

### 6. Testo dei link fuori contesto (2.4.4)

«Scopri di più» o «Guarda il progetto» ripetuti otto volte nella stessa pagina: chi naviga per elenco di link sente otto voci identiche. Il testo del link, o il suo nome accessibile, deve dire dove porta.

### 7. Contrasto su immagini e sfumature (1.4.3, 1.4.11)

Testo sopra una foto o una sfumatura: lo strumento spesso risponde «incompleto», non passa né fallisce. Guarda il punto peggiore dello sfondo, non la media. Vale anche per bordi dei campi, icone e indicatori di fuoco (contrasto dei componenti, 3:1).

## Vincoli

- **HTML semantico prima dell'ARIA.** Se basta un `<button>`, non proporre `role="button"`.
- **Non contraddire le misure già fatte**: se il progetto ha una tabella di contrasti calcolati, quelli sono rapporti misurati, non stime.
- La lingua della pagina è dichiarata (`lang="it"` per un sito italiano) e le etichette sono nella stessa lingua.

## Come rispondi

Elenco ordinato per gravità reale: quanto impedisce di completare un'azione, non quanto è formalmente scorretto. Per ogni voce:
- dove: `file:riga`, oppure pagina ed elemento;
- il criterio WCAG, con il numero;
- **la correzione minima**, non la riscrittura del componente;
- se è un falso positivo di uno strumento, dillo e spiega perché.

Proponi le correzioni; modifica i file solo se te lo chiedono.
