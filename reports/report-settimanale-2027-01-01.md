# Report settimanale — Il Fenicio Gin — 2027-01-01 (venerdì, Capodanno)

**Fase:** pre-lancio, shop "In arrivo" (lista d'attesa). Vendite/ordini: n/d (Stripe non autorizzato, nessun dato dal 15/10).

## 1. Stato sito 🔴
- **Nessun report monitor** (ultimo: 15/10). Health check non eseguito per la 6ª settimana: `ilfeniciogin.it` e `buy.stripe.com` bloccati dal proxy della sessione. Non sappiamo se sito e checkout funzionino.
- **Audit UX 26/12: 15 miglioramenti (5 urgenti)**: `hero.jpg` 4,8 MB (LCP pessimo su mobile), age gate solo su index/shop con flash di contenuto, **Google Analytics attivo prima del consenso cookie** (rischio GDPR), CTA hero che non porta alla lista d'attesa.
- **Conformità 29/12: non verificabile lato Stripe** (OAuth rifiutato). Incoerenze lato sito: Termini "spedizione sempre gratuita" vs regola attesa da 3 bottiglie; Klarna citata ma non confermata; Termini descrivono vendita attiva mentre lo shop è lista d'attesa.
- **Visibilità 31/12**: il brand non esce cercando "il fenicio gin" né su query generiche. Sitemap/robots ok; servono Search Console, title/meta, link esterni.
- **Prezzo**: analisi 31/12 usa 44,90 € (margine ~50%); social e briefing usano 39,90 €. Listino ancora da decidere.

## 2. Social 🟡
- **Piani creati:** `social/piano-2026-12-28.md` e `social/piano-settimana-2026-12-27.md` (due piani per la stessa settimana, 28/12–3/1: rischio doppioni/contrasti, es. offerta Capodanno "segnaposto"). Trend giornalieri fino a oggi.
- **Pubblicato?** Non verificabile dal repo: controllare a mano IG/FB/TikTok (28, 29, 30, 31/12). Restano 1/1 (oggi) e 3/1.
- **Problemi aperti:** CTA "ordina / link in bio" senza checkout attivo; validare offerta e botaniche prima di pubblicare.
- **Spunti 1/1:** Martini Highball (drink 2027), Dry January "bere meno, bere meglio", reel "Loading 2027", carosello "Yes… But".

## 3. Mercato
- Gin = 3ª categoria spirits in Italia; Italia 6° paese al mondo per consumo di gin a valore. GDO 2024 (NielsenIQ): gin, RTD, aperitivi, spumanti > 1 mld € (+4% valore); aperitivi classici/vermouth in calo (-5,2% volume). IWSR: gin premium/super premium ~+10% annuo fino al 2026.
- **E-commerce spirits:** nessuna cifra Italia affidabile; stima globale ~6% del volume off-trade online entro il 2025. Operatori: Spirit Academy, MySpirits, GinShop, The Gin Way. Logistica decisiva.
- **Competitor (ricerca 30/12):** Hendrick's cacao-arancio, restyling Malfy, Edgar Sopper (Gruppo Montenegro), Niro, Villa Ascenti (Diageo). Promo natalizie -10% su marketplace. Crescono low/no-ABV e RTD.
- Limite: dati per lo più 2024, nessuna news datata dicembre 2026.
- Fonti: [ItaliaOggi](https://www.italiaoggi.it/settori/agroalimentare/gin-e-cocktail-e-boom-di-prodotti-premium-e-ready-to-drink-ecco-i-numeri-dy7uowzf), [Il Sole 24 Ore](https://en.ilsole24ore.com/art/gin-still-runs-italy-and-dreams-of-overtaking-rum-whisky-and-vodka-AFlWuTAC), [GEL Proximity](https://gelproximity.com/en/?p=3732), [Bottle of Italy](https://bottleofitaly.com/collections/produttore-ginnic-gin), [Trovaprezzi Spirit Academy](https://www.trovaprezzi.it/negozi/spiritacademy)

## 4. Top 3 priorità per la settimana prossima
1. **Verifica manuale sito + checkout e sblocco accessi**: home, shop, 6 link Stripe, acquisto di prova da mobile; allowlist `ilfeniciogin.it`/`buy.stripe.com`; riautorizzare Stripe. (Ricorrente da 6 settimane: blocco n.1.)
2. **Fix urgenti sito**: Consent Mode v2 su GA4 (compliance), hero in WebP <250 KB, CTA hero = "Entra in lista d'attesa"; decidere un solo prezzo (39,90 vs 44,90 €) e allineare Termini (spedizione, Klarna).
3. **Visibilità + Dry January/Epifania**: Search Console + title/meta; contenuti "bere meno, bere meglio" e Martini Highball con CTA lista d'attesa; unificare i due piani social.

## 5. Opportunità da non perdere
**Epifania (6/1) + Dry January "meno ma meglio"**: bundle/scorta di gennaio con spedizione gratuita sopra soglia, e raccolta iscrizioni alla lista d'attesa con un incentivo di lancio (es. accesso prioritario o codice). Il gin è in salita nel premium e il mercato è in cerca di qualità vs quantità: catturare ora i contatti prima del lancio dello shop.
