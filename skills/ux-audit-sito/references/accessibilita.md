# Accessibilità

Un sito accessibile funziona per chi vede poco, usa solo la tastiera o un lettore di schermo, e funziona meglio per tutti. Dal 28 giugno 2025 in Italia l'accessibilità è un obbligo di legge anche per molti negozi online (European Accessibility Act, D.lgs. 82/2022), con eccezioni per le microimprese: se il titolare chiede se lo riguarda, suggerisci di verificarlo con chi segue gli aspetti legali. Molti punti si verificano solo a mano o con strumenti dedicati (WAVE, axe, lettore di schermo): segnalali come «da verificare» con lo strumento da usare.

## Contrasto e colore
- **Contrasto del testo normale almeno 4,5:1** (WCAG AA), **3:1 per il testo grande** (da 18 px, o 14 px in grassetto), compresi bottoni ed etichette. Foto per i casi evidenti; misura precisa a mano. Gravità 2-3.
- **Le informazioni non passano solo dal colore**: errori con icona e testo, disponibilità scritta e non solo pallino verde o rosso. Foto. Gravità 2.

## Immagini e contenuti
- **Testo alternativo descrittivo sulle immagini che informano** (prodotti, banner con testo, icone senza scritta). la lettura dell'HTML riporta le immagini senza alt. Gravità 2.
- **Alt vuoto sulle immagini decorative**, così il lettore di schermo le salta. HTML. Gravità 1.
- **Sottotitoli sui video con parlato**. A mano. Gravità 2.
- **Link che dicono dove portano** («Scopri la collezione autunno», non «clicca qui» o «leggi di più» ripetuti). HTML. Gravità 1-2.

## Tastiera e lettori di schermo
- **Tutto il percorso d'acquisto si fa con la sola tastiera** (Tab, Invio, Esc): menu, filtri, varianti, carrello, checkout. A mano. Gravità 3 se il checkout non si completa.
- **Indicatore di focus visibile** su tutti gli elementi interattivi. A mano. Gravità 2.
- **Componenti personalizzati con gli attributi giusti** (menu a tendina, cursori del prezzo, finestre: aria-label, aria-expanded, ruoli). HTML parziale, verifica a mano. Gravità 2.
- **Zone della pagina dichiarate** (header, nav, main, footer). HTML. Gravità 1.
- **Prova con VoiceOver o NVDA** dei passaggi principali: home, ricerca, scheda prodotto, checkout. A mano. Gravità 2-3.

## Moduli
- **Etichette vere sui campi**, non solo il testo segnaposto che sparisce mentre si scrive. HTML. Gravità 2.

## Movimento e dimensioni
- **Testo ingrandibile al 200%** senza che la pagina si rompa. A mano. Gravità 2.
- **Animazioni e caroselli che si possono fermare**. Foto + a mano. Gravità 1-2.
