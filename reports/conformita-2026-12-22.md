# Conformità Sito–Stripe — 2026-12-22

**Stato generale: NON VERIFICABILE (Stripe non accessibile) — lato sito: incoerenze rilevate**

## Verifica Stripe
Il server MCP Stripe ha rifiutato la connessione (sign-in scaduto, richiesta nuova autorizzazione). Non è stato possibile leggere prodotti, prezzi, payment link e metodi di pagamento. I punti 2, 3, 4 (lato Stripe) e 5 non sono verificabili.

## Cosa risulta dal sito
- `shop.html`: pagina "Sta arrivando" (lista d'attesa). **Nessun prezzo, nessun pulsante di acquisto, nessun payment link.** Unico prodotto: Il Fenicio Gin 700ml 40% vol.
- `index.html`: nessun prezzo.
- `termini.html`: prezzi in € IVA inclusa 22%; pagamento via Stripe; metodi: Visa, Mastercard, American Express, Apple Pay, Google Pay, **Klarna**; "La spedizione è sempre gratuita".

## Discrepanze
1. **Spedizione**: i Termini dicono "sempre gratuita"; la regola attesa è "gratuita da 3 bottiglie". Incoerente (e nello stesso paragrafo si parla di "spese di spedizione, se applicabili").
2. **Klarna** è citato nei Termini ma non nell'elenco atteso dei metodi (Visa, MC, Amex, Apple Pay, Google Pay): da verificare che sia abilitato in Stripe.
3. Termini descrivono vendita online attiva mentre lo shop è ancora in pre-lancio (nessun prezzo pubblicato).

## Azioni raccomandate
- Rieseguire il sito-check dopo aver ri-autorizzato il connettore Stripe (impostazioni connettori claude.ai).
- Allineare i Termini sulla spedizione (gratuita da 3 bottiglie, oppure sempre gratuita, e configurare di conseguenza le shipping rates Stripe).
- Confermare o rimuovere Klarna dai Termini in base ai metodi abilitati in Stripe.
- Alla pubblicazione dei prezzi, verificare corrispondenza con prezzi/prodotti Stripe.
