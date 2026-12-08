# Conformità Sito-Stripe — 2026-12-08

**Stato generale: DISALLINEATO (verifica Stripe NON eseguibile)**

Il connettore Stripe richiede autenticazione OAuth e non era utilizzabile: nessun dato Stripe (prodotti, prezzi, payment links, metodi di pagamento) è stato letto. Il confronto sito↔Stripe non è quindi possibile. Sono emerse però incoerenze interne al sito.

## Cosa c'è sul sito
- `shop.html`: pagina "coming soon" con lista d'attesa. **Nessun prezzo, nessun payment link Stripe.** Unico prodotto: Il Fenicio Gin 700ml 40% vol. `index.html` / `il-gin.html`: nessun prezzo.
- `termini.html`: prezzi in € IVA 22% inclusa (nessun importo indicato); "La spedizione è sempre gratuita" (riga 74); pagamenti via Stripe con Visa, Mastercard, American Express, Apple Pay, Google Pay e **Klarna** (riga 82).

## Discrepanze
1. **Stripe non verificabile** (OAuth non autorizzato; stesso problema nei report del 13-15 ottobre).
2. **Spedizione**: i Termini dicono "sempre gratuita", mentre la regola di riferimento è gratuita da 3 bottiglie. Nella stessa sezione (riga 74) si dice anche che le spese "se applicabili" sono indicate separatamente: testo contraddittorio. Inoltre il rimborso esclude "le spese di spedizione originali" (riga 110).
3. **Klarna** citato nei Termini ma non nell'elenco di riferimento (Visa, Mastercard, Amex, Apple Pay, Google Pay): da verificare se abilitato su Stripe.
4. **Shop senza prezzi/prodotti**: nessuna corrispondenza possibile con il catalogo Stripe finché lo shop non è attivo.

## Azioni raccomandate
1. Riautorizzare il connettore Stripe nelle impostazioni connettori di claude.ai, poi rilanciare il controllo.
2. Allineare i Termini sulla spedizione (es. "gratuita da 3 bottiglie") o confermare la policy "sempre gratuita" e configurare Stripe di conseguenza; eliminare la frase "se applicabili".
3. Verificare in Stripe (Impostazioni → Metodi di pagamento) carte, Apple Pay, Google Pay, Klarna e allineare l'elenco nei Termini.
4. Al lancio dello shop, pubblicare prezzi sul sito identici a quelli dei Prezzi/Payment Links Stripe.
