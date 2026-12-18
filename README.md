# UX starter kit for agents

Tredici skill scritte a mano dal [Web designer freelance Simone Apicella](https://simoneapicella.it/) per far lavorare un agente IA (Claude Code, Cursor, Codex, Hermes o simili) come un consulente UX su siti che vendono: e-commerce e siti di servizi. In italiano, pensate per parlare con il titolare del sito, non con un designer.

*Thirteen handmade Agent Skills that turn an AI agent into a UX consultant for e-commerce and service websites. Written in Italian.*

Le skill nascono dentro l'agente UX di [Bansoo](https://bansoo.it). Qui sono in versione generica: non dipendono da nessun prodotto.

## Il metodo

Ogni risposta segue la stessa catena: **dati → priorità → intervento → perché**.

1. **Regia** (`ux-presentare-i-dati`): legge quello che c'è sul sito, ordina i problemi (blocchi, dubbi nel momento della decisione, attrito, cosmetica) e risponde con una cosa sola da fare per prima.
2. **Lavoro specifico**, quando la domanda lo chiede: audit pagina per pagina, confronto con i concorrenti, nuova struttura di una pagina, conversione di una pagina o di un modulo.
3. **Il perché**, con le leggi UX (`ux-leggi-*`): una legge serve a rendere solido un consiglio, non a fare lezione. Prima il problema e l'intervento, poi il perché in una frase.

Le regole che valgono ovunque:

- **Prima di affermare, si guarda il sito**: screenshot da telefono per come appare, HTML o testo per cosa c'è scritto. Senza una prova un punto è «da verificare», non «da sistemare».
- **Ogni affermazione dice da dove viene**: un dato del sito, uno screenshot, una pratica comune. Mai numeri inventati, mai aumenti di conversione promessi.
- **Gravità da 0 a 4** (scala di Nielsen) e priorità che tiene conto di quanto il punto è vicino all'acquisto e di quanto costa sistemarlo.
- **Telefono prima**: quello che non sta nei primi due schermi del telefono lo vede molta meno gente.
- **Niente pattern ingannevoli**: urgenza finta, prezzi barrati non veri (art. 17-bis Codice del consumo), scelte precompilate a sfavore del cliente. Ogni legge UX ha una sezione «Limiti» che dice dove smette di aiutare e inizia a ingannare.

## Le skill

| Skill | Quando |
|---|---|
| `ux-presentare-i-dati` | Regia: «come va il mio sito?», «cosa sistemo prima?», «perché non vendo?» |
| `ux-audit-sito` | Audit con checklist per sezione (tutto il sito, home, categoria e ricerca, scheda prodotto, carrello, checkout, conferma d'ordine, accessibilità, velocità, siti di servizi) |
| `ux-confronto-concorrenti` | Confronto su 40 criteri in 6 gruppi: punti di forza, gap critici, interventi veloci |
| `ux-struttura-pagina` | Wireframe scritto di una scheda prodotto o di una pagina servizio, pensato per il telefono |
| `page-cro` | Conversione di una pagina: proposta, titolo, bottoni, fiducia, obiezioni, attrito, testi alternativi |
| `form-cro` | Moduli: quanti campi, quali, in che ordine, errori, moduli a più passi |
| `ux-revisione-testi` | Revisione dei testi: voce, promesse che reggono «come lo so?», italiano scritto, coerenza fra le pagine, modulo di contatto |
| `ux-revisione-accessibilita` | Accessibilità oltre i controlli automatici: testi alternativi, ordine di lettura, fuoco, errori dei moduli, colore, link, contrasto |
| `ux-leggi-percezione` | Gestalt, Von Restorff, attenzione selettiva, estetica e usabilità: «non si nota», «è confuso» |
| `ux-leggi-scelte` | Hick, Miller, carico cognitivo, chunking, Tesler: «troppe scelte», «troppo testo» |
| `ux-leggi-interazione` | Fitts, Doherty, Jakob, Postel, flusso: «da telefono non si tocca», «è lento», «voglio un design originale» |
| `ux-leggi-memoria-motivazione` | Picco e fine, posizione in serie, Zeigarnik, traguardo vicino, distorsioni cognitive |
| `ux-leggi-principi` | Rasoio di Occam e Pareto: «da dove parto?», «cosa tolgo?» |

Ogni skill è una cartella con `SKILL.md` e, quando serve, una cartella `references/` che l'agente apre solo al bisogno (le checklist dell'audit, una scheda per ogni legge UX con dove si vede, come si controlla, cosa consigliare, come spiegarla al titolare e i limiti).

## Cosa serve all'agente

Indispensabili:

- **Screenshot di una pagina**, da telefono e da computer: un browser automatizzato (Playwright, Chrome DevTools MCP, Claude in Chrome o simili). Nelle checklist «Foto» vuol dire screenshot.
- **Lettura della pagina**: HTML o testo (un web fetch va bene).

Utili, se ci sono:

- misure di velocità: [PageSpeed Insights](https://pagespeed.web.dev) e Core Web Vitals;
- mappa di calore: Microsoft Clarity, Hotjar o simili (sotto le 20 visite per pagina non si traggono conclusioni);
- le domande che i clienti fanno in chat, per email o all'assistenza;
- audit precedenti e un confronto con i concorrenti.

Senza questi dati le skill funzionano lo stesso: lo dicono e indicano come ottenerli.

## Installazione

Sono Agent Skills standard: una cartella per skill con un `SKILL.md` che ha `name` e `description` nel frontmatter.

Claude Code, per tutti i progetti:

```bash
git clone https://github.com/simonduemila-byte/ux-starter-kit-for-agents.git
cp -R ux-starter-kit-for-agents/skills/* ~/.claude/skills/
```

Oppure solo in un progetto, dentro `.claude/skills/`. Per altri agenti che leggono le skill (Codex, Cursor, Hermes Agent) copia le cartelle dove l'agente le cerca.

Le `description` contengono le frasi con cui le persone chiedono davvero aiuto («il modulo è lungo», «la gente arriva ma non compra»): sono quelle che fanno scegliere la skill giusta all'agente.

## Fonti

- Le schede delle leggi UX riprendono i concetti di [Laws of UX](https://lawsofux.com) di Jon Yablonski: riscritte per i siti che vendono, non tradotte. Ogni scheda cita la pagina d'origine.
- WCAG 2.2 del W3C per i criteri di accessibilità; studio Deque (2021) sulla copertura dei test automatici.
- Scala di gravità di Jakob Nielsen; dati sul checkout del Baymard Institute; soglie dei Core Web Vitals di Google; contrasto WCAG 2.x AA.
- `page-cro` e `form-cro` prendono nome e impostazione dalle skill omonime della raccolta *marketingskills* di Corey Haines, riscritte in italiano e adattate ai negozi online e ai siti di servizi.

## Autore

Metodo e skill: [Web designer freelance Simone Apicella](https://simoneapicella.it/).
