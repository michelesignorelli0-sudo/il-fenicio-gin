# Conformità sito–Stripe — 2026-12-15

**Stato generale: DISALLINEATO (verifica Stripe non eseguibile) — il server MCP Stripe richiede nuovo login (OAuth), quindi prodotti, prezzi, payment link e metodi di pagamento non sono stati letti.**

## Lato sito (verificato)
- `shop.html`: pagina "coming soon" con lista d'attesa (web3forms). **Nessun prezzo, nessun checkout, nessun link Stripe.** Prodotto: Il Fenicio Gin 700ml, 40% vol.
- `index.html`, `il-gin.html`: nessun prezzo né link di pagamento.
- `termini.html`: prezzi in € IVA inclusa 22%; ordine perfezionato via Stripe; metodi accettati: Visa, Mastercard, American Express, Apple Pay, Google Pay e **Klarna**; spedizione in Italia 24/48h; "La spedizione è sempre gratuita".

## Discrepanze
1. **Stripe non verificabile**: connessione MCP Stripe rifiutata (serve autenticazione). Nessun confronto prezzi/prodotti/payment link/metodi possibile.
2. **Spedizione**: i termini dicono "sempre gratuita" (e nello stesso paragrafo "spese di spedizione, se applicabili…"), mentre la regola attesa è "gratuita da 3 bottiglie". Incoerenza sul sito.
3. **Klarna** è dichiarato nei termini ma non è nell'elenco atteso (Visa, MC, Amex, Apple Pay, Google Pay): da verificare se abilitato in Stripe.
4. **Vendita online dichiarata nei termini ma shop non attivo** (nessun prezzo/checkout sul sito).

## Azioni raccomandate
- Rieffettuare il login al connettore Stripe (impostazioni connettori claude.ai) e rilanciare il controllo.
- Allineare `termini.html` sulla spedizione (gratuita da 3 bottiglie, o sempre gratuita) e con la shipping rate Stripe.
- Verificare/aggiornare l'elenco metodi di pagamento (Klarna) con la dashboard Stripe.
- Quando lo shop andrà online, esporre prezzi IVA inclusa uguali ai Price Stripe.
