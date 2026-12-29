# Conformità sito–Stripe — 2026-12-29

## Stato generale: NON VERIFICABILE (lato Stripe) — nessun prezzo online sul sito

Il connettore Stripe richiede nuovo login (OAuth rifiutato): prodotti, prezzi, payment link e metodi di pagamento Stripe NON sono stati letti. Il confronto completo non è stato eseguito.

## Lato sito (verificato)
- shop.html / index.html / il-gin.html: nessun prezzo in € né link di pagamento Stripe. Lo shop è in modalità pre-lancio ("Avvisami al lancio").
- termini.html: prezzi in € IVA inclusa 22%; pagamento tramite Stripe.
- termini.html r.79: "La spedizione è sempre gratuita" (spedizione solo in Italia, 24/48h).
- termini.html r.87: metodi accettati: Visa, Mastercard, American Express, Apple Pay, Google Pay e **Klarna**.

## Discrepanze / incoerenze
1. **Spedizione**: il brief indica "gratuita da 3 bottiglie", ma i Termini dicono "sempre gratuita". Va allineato il testo (o la regola) e la configurazione Stripe.
2. **Klarna** è dichiarata nei Termini ma non è nell'elenco metodi atteso (Visa, MC, Amex, Apple Pay, Google Pay): verificare che sia abilitata in Stripe, altrimenti rimuoverla dal testo.
3. Prezzi/prodotti: non confrontabili (sito senza prezzi, Stripe non accessibile).

## Azioni raccomandate
- Rieffettuare il login al connettore Stripe (impostazioni connettori claude.ai) e rilanciare il controllo.
- Decidere la regola di spedizione e uniformare termini.html e Stripe (shipping rates).
- Verificare in Stripe > Impostazioni > Metodi di pagamento: carte, Amex, Apple Pay, Google Pay, Klarna.
- Prima del lancio dello shop, creare prodotti/prezzi in Stripe e pubblicare gli stessi importi sul sito.
