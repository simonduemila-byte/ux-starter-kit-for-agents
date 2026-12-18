# Velocità e tecnica

Per la velocità parti dalle misure vere (PageSpeed Insights da telefono, pagina per pagina, con le cause): sono più affidabili di qualsiasi stima. I dati dei visitatori reali (Core Web Vitals raccolti da Chrome) valgono più della misura di laboratorio, che è una sola prova simulata.

## Velocità (soglie di Google, da telefono)
- **Contenuto principale visibile (LCP) entro 2,5 secondi**: buono; oltre 4 secondi è scarso. Gravità 3 se scarso sulla scheda prodotto o sul checkout.
- **Risposta al tocco (INP) entro 200 millisecondi**: oltre, il sito sembra bloccato. Gravità 2-3.
- **Stabilità (CLS) entro 0,1**: elementi che si spostano durante il caricamento fanno toccare la cosa sbagliata. Gravità 2-3.
- **Da computer** le soglie sono le stesse, ma il problema pesa di più da telefono, dove arriva la maggior parte delle visite.
- Spiega i numeri con un'immagine concreta: «la foto principale compare dopo 4 secondi: metà di chi entra vede ancora una pagina vuota».

## Immagini
- **Formati moderni** (WebP o AVIF) e dimensioni giuste: niente foto da 4000 pixel in un riquadro da 400. HTML (estensioni delle immagini) + cause indicate da PageSpeed Insights. Gravità 2.
- **Caricamento ritardato** delle immagini sotto il primo schermo (loading lazy), mai per l'immagine principale. HTML. Gravità 2.

## Sicurezza e tecnica
- **HTTPS ovunque**, nessuna risorsa in chiaro. HTML. Gravità 4 su checkout e moduli.
- **Pagine 404 gestite** con una pagina utile e redirect per i vecchi indirizzi importanti. Gravità 2.
- **Banner dei cookie conforme**: accettare, rifiutare e personalizzare con la stessa facilità; rifiutare non deve essere nascosto. Foto (prima immagine «all'arrivo»). Gravità 2-3, è anche un tema legale.
- **Statistiche con gli eventi del negozio** (visualizzazione prodotto, aggiunta al carrello, inizio checkout, acquisto) in Google Analytics 4 o simili: senza, non si misura l'effetto delle modifiche. Chiedi al titolare. Gravità 2.
- **Sitemap e robots.txt** in ordine: per questi e per i dati strutturati rimanda alun'analisi SEO.
