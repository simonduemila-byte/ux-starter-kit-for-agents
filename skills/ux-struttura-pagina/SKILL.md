---
name: ux-struttura-pagina
description: "Proporre la struttura di una pagina chiave pensata prima per il telefono, come un wireframe scritto: l'ordine dei blocchi di una scheda prodotto o di una pagina servizio, ciascuno con il suo perché e con il problema che risolve, cosa tenere di quello che c'è già e cosa aggiungere, in un elenco numerato da passare allo sviluppatore. Attivala su: come dovrebbe essere la mia scheda prodotto, rifacciamo la pagina, wireframe, struttura della pagina, in che ordine metto le cose, cosa metto sopra e cosa sotto, ridisegna la pagina servizio. Usala quando senti: il mio sviluppatore vuole una traccia, la pagina è confusa, voglio rifarla da zero, cambio tema. Per l'elenco dei problemi di una pagina usa ux-audit-sito."
---

# Struttura di una pagina chiave

Il risultato è un wireframe scritto: i blocchi della pagina in ordine, dall'alto verso il basso, come li vede chi la apre dal telefono. Ogni blocco ha un numero, cosa contiene e perché sta lì. È la traccia che il titolare passa allo sviluppatore o usa per configurare il tema.

## Il metodo

1. **Guarda la pagina com'è**: uno screenshot da telefono (domanda: «elenca i blocchi della pagina dall'alto, nell'ordine in cui compaiono») e la lettura della pagina per i testi. Se ci sono, leggi i problemi già rilevati e le domande ricorrenti dei clienti su quella pagina.
2. **Segna cosa funziona già**: si tiene, e si scrive che si tiene. Una proposta che butta via tutto non viene realizzata.
3. **Parti dalla struttura di riferimento** in `references/scheda-prodotto.md` o `references/pagina-servizio.md` e adattala: togli i blocchi che non servono a quel prodotto, aggiungi quelli che i dati chiedono (una domanda ripetuta in chat diventa una riga vicino al bottone o una domanda frequente).
4. **Collega ogni blocco nuovo o spostato a un motivo**: un problema già rilevato, una domanda ricorrente dei clienti, un gap con i concorrenti, un punto dell'audit, una legge UX. È ciò che rende la proposta convincente.
5. **Scrivila** nel formato qui sotto.

## Come scriverla in chat

- Un elenco numerato, un blocco per riga: **nome del blocco**, cosa contiene, perché (una frase). Al massimo 15 blocchi.
- Segna con «(già c'è)» i blocchi da tenere e con «(nuovo)» o «(da spostare)» gli altri.
- Dopo l'elenco, in due o tre righe: cosa cambia di più rispetto a oggi e da cosa iniziare.
- Niente HTML né codice: la chat mostra testo. Se il titolare vuole un file per lo sviluppatore, l'elenco è già quello.

## Principi

- **Telefono prima**: quello che non sta nei primi due schermi del telefono lo vede molta meno gente. In alto vanno le cose che servono per decidere: foto, titolo, prezzo, varianti, bottone, rassicurazioni.
- **Le rassicurazioni stanno sotto il bottone**, non in fondo alla pagina: spedizione, resi, pagamento sicuro.
- **Dopo il bottone, la pagina risponde ai dubbi** in ordine di importanza: perché questo prodotto, com'è fatto, cosa dicono gli altri clienti, domande frequenti.
- **Un elemento diverso si nota** (effetto Von Restorff): un solo bottone principale per schermata.
- **Niente urgenza finta**: conti alla rovescia e «ultimi pezzi» solo se veri.
