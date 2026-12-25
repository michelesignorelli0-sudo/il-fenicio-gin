# Report settimanale — Il Fenicio Gin — 2026-12-25 (venerdì, Natale)

**Fase:** pre-lancio, shop "In arrivo" (lista d'attesa). Vendite/ordini: n/d (Stripe non autorizzato, nessun dato dal 15/10).

## 1. Stato sito 🔴
- **Nessun report monitor** (ultimo: 15/10). Health check non eseguito per la 5ª settimana: `ilfeniciogin.it` e `buy.stripe.com` bloccati dal proxy della sessione. Non sappiamo se sito e checkout funzionino (non significa che siano giù).
- **Conformità 22/12: non verificabile lato Stripe**, incoerenze lato sito: Termini dicono spedizione "sempre gratuita" (attesa: da 3 bottiglie); Klarna citato ma non confermato; Termini descrivono vendita attiva mentre `shop.html` è lista d'attesa senza prezzi.
- **Audit UX 19/12: 13 miglioramenti (4 urgenti)**: hero 4,8 MB, font TTF ~1,5 MB, CTA primaria che non porta alla lista d'attesa, copy home vago/in inglese.
- **Visibilità 24/12**: il brand non esce cercando "il fenicio gin"; assenti su query generiche. Servono Search Console, pagina brand, link esterni.

## 2. Social 🟡
- **Piani creati:** `social/piano-2026-12-21.md` (5 post, 21-27/12) e `social/piano-settimana-2026-12-20.md` (altro job, rischio doppioni). Trend giornalieri fino al 25/12.
- **Pubblicato?** Non verificabile dal repo: controllare a mano IG/FB (post 21, 22, 23, 24/12). Resta il post del 27/12 (verso Capodanno).
- **Problemi aperti:** molti post hanno CTA "link in bio / ordina" ma non c'è checkout attivo; alcuni promettono consegna natalizia senza conferma corriere.
- **Prezzo incoerente:** social/briefing 39,90 € vs analisi prezzi 24/12 su 44,90 € (margine ~14 € lordi a 44,90). Va deciso un unico listino.

## 3. Mercato
- Gin = 3ª categoria spirits in Italia; GDO 2024 (NielsenIQ) gin, RTD, aperitivi, spumanti > 1 mld € (+4% valore); trainano gin, premium e premiscelati. IWSR: gin premium/super premium ~+10% annuo fino al 2026. Aperitivi classici e vermouth in calo (-5,2% volume).
- **E-commerce spirits:** nessuna cifra Italia affidabile trovata; stima ~6% del volume off-trade spirits online entro il 2025 (GEL Proximity); logistica e costi last-mile determinanti. Rivenditori specializzati: Spirit Academy, MySpirits, Bottle of Italy.
- **Competitor:** Hendrick's cacao-arancio, restyling Malfy, Edgar Sopper (Gruppo Montenegro), Niro; promo natalizie -10% sui marketplace. Crescono low/no-ABV e RTD.
- Fonti: [ItaliaOggi](https://www.italiaoggi.it/settori/agroalimentare/gin-e-cocktail-e-boom-di-prodotti-premium-e-ready-to-drink-ecco-i-numeri-dy7uowzf), [Il Sole 24 Ore](https://en.ilsole24ore.com/art/gin-still-runs-italy-and-dreams-of-overtaking-rum-whisky-and-vodka-AFlWuTAC), [GEL Proximity](https://gelproximity.com/en/?p=3732), [Bottle of Italy](https://bottleofitaly.com/collections/produttore-ginnic-gin)

## 4. Top 3 priorità per la settimana prossima
1. **Verifica manuale sito + checkout e sblocco accessi**: home, shop, 6 link Stripe, acquisto di prova da mobile; allowlist `ilfeniciogin.it`/`buy.stripe.com`; riautorizzare Stripe. (Ricorrente da 5 settimane: è il blocco n.1.)
2. **Un solo prezzo, una sola CTA**: decidere 39,90 vs 44,90 €, allineare Termini (spedizione, Klarna) e sostituire "ordina" con "Entra in lista d'attesa" finché lo shop non è attivo.
3. **Capodanno/Dry January + fix performance home**: contenuti brindisi e "bevi meno, bevi meglio" con CTA lista d'attesa; comprimere hero/font (WebP/WOFF2) e mettere la CTA waitlist nell'hero.

## 5. Opportunità da non perdere
**Bundle "Fenicio + tonica italiana premium" con serve signature a 3 ingredienti**, lanciato per Dry January/San Valentino: alza lo scontrino, protegge il prezzo singolo e dà contenuti social e SEO ("idee regalo gin"). Preparare ora la pagina e raccogliere in waitlist le prime 10 recensioni/testimonianze.
