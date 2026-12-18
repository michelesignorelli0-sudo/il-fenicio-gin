# Report settimanale — Il Fenicio Gin — 2026-12-18 (venerdì)

**Fase:** pre-lancio, shop ancora "In arrivo" (lista d'attesa). Natale tra 7 giorni. Vendite/ordini: n/d (Stripe non autorizzato, nessun dato dal 15/10).

## 1. Stato sito 🔴
- **Nessun report monitor questa settimana** (ultimo: 15/10). Briefing del 14/12: health check non eseguito per la 4ª settimana. `ilfeniciogin.it` e `buy.stripe.com` sono bloccati dal proxy della sessione (403), quindi non sappiamo se il sito funzioni. Non significa che sia giù.
- **Conformità 15/12: DISALLINEATO.** Stripe non verificabile (serve nuovo login). `shop.html` è una pagina "coming soon" senza prezzi né checkout, mentre `termini.html` descrive un acquisto online. Spedizione "sempre gratuita" nei Termini, ma la regola attesa è "da 3 bottiglie". Klarna è citato ma non confermato.
- **Audit UX 12/12:** 4 urgenti.
  - Hero da 4,8 MB.
  - Google Analytics parte prima del consenso, in contrasto con il banner.
  - Nessuna CTA verso la lista d'attesa in home.
  - Hero senza proposta di valore ("cambia colore" non compare).
- **Visibilità (17/12):** il brand non esce nemmeno cercando "il fenicio gin". Mancano Search Console e link esterni.

## 2. Social 🟡
- **Piano creato:** `social/piano-2026-12-14.md` (5 post, 14-20/12) più `piano-settimana-2026-12-14.md` (altro job, rischio doppioni). Trend giornalieri fino al 18/12.
- **Pubblicato?** Non verificabile dal repo. Controllare a mano IG/FB: Reel 14/12, Story 15/12, carosello 17/12, Reel regalo 18/12 (oggi). Restano il Post del 20/12.
- **Aperto:** il Post 2 ha il placeholder `[DATA da confermare col corriere]`. I post con CTA "link in bio / ordina" non hanno un checkout attivo: serve una CTA waitlist.
- **Prezzo incoerente:** social e briefing dicono 39,90 €; l'analisi prezzi del 17/12 ragiona su 44,90 €. Il listino va deciso.

## 3. Mercato
- **Gin in crescita:** 3ª categoria spirits in Italia (328,7 M€ nel 2025). Il premium/super premium è a doppia cifra. Nel 2024 gin, RTD, aperitivi e spumanti nella GDO superano 1 mld € (NielsenIQ, +4% a valore).
- **Prezzi (17/12):** Malfy ~29-38 €, Gin Mare 33-37 €, Hendrick's ~39 €, craft italiani 46-47 € a listino (spesso -13/21%). Con tutti in promo natalizia (-10%), un prezzo sopra i 39,90 € è difficile da giustificare senza notorietà.
- **Novità (16/12):** Hendrick's cacao-arancio, restyling bottiglia Malfy, Edgar Sopper (Gruppo Montenegro) e altri premium italiani. In crescita analcolico e RTD (Martin Miller's Zerø, Ginarte x Galvanina).
- **E-commerce spirits:** le ricerche online non hanno dato cifre Italia affidabili. Esistono rivenditori specializzati (Spirit Academy, MySpirits, Bottle of Italy) dove un listing può dare visibilità.
- **Normativa:** verificare con un consulente verifica età online e accise per spedizioni UE.

## 4. Top 3 priorità per la prossima settimana
1. **Verifica manuale sito + checkout e riautorizzazione Stripe.** Home, shop e 6 link Stripe, più un acquisto di prova da mobile. Sbloccare `ilfeniciogin.it` e `buy.stripe.com` nell'allowlist e riautorizzare il connettore Stripe. Senza questo, social e Natale puntano a un percorso non verificato.
2. **Allineare offerta e messaggi: un solo prezzo, una sola CTA.** Decidere il listino (39,90 vs 44,90 €), correggere spedizione e Klarna in `termini.html` e sostituire "ordina" con "Entra in lista d'attesa" finché lo shop non è attivo. Compilare la data limite ordini col corriere e scegliere un solo piano social.
3. **Quick win tecnici e SEO.** Comprimere l'hero (4,8 MB → WebP), mettere Analytics dietro consenso con "Rifiuta", aggiungere la CTA waitlist e il claim "cambia colore" in home. Registrare il sito su Search Console e Bing e inviare la sitemap.

## 5. Opportunità da non perdere
**Bundle regalo Natale/Capodanno (gin + tonica premium italiana).** Tutti i competitor stanno facendo promo natalizie, mentre il Fenicio ha un differenziatore unico (il gin che cambia colore). Un reel "il colore cambia" sul regalo, una confezione con biglietto e un messaggio "3 ingredienti" sfruttano i trend 2026. Con lo shop non attivo, il bundle può partire come prenotazione/lista d'attesa con offerta lancio per i primi iscritti, e la partnership con un produttore di toniche (modello Ginarte x Galvanina) resta valida per gennaio.

## Fonti web
- [ItaliaOggi — gin, cocktail e RTD](https://www.italiaoggi.it/settori/agroalimentare/gin-e-cocktail-e-boom-di-prodotti-premium-e-ready-to-drink-ecco-i-numeri-dy7uowzf)
- [Milano Finanza — gin mediterraneo](https://www.milanofinanza.it/news/gin-mediterraneo-202406041251478517)
- [Statista — spirits Italia](https://www.statista.com/outlook/emo/beverages/alcoholic-drinks/spirits/italy/)
- [GelProximity — spirits e-commerce](https://gelproximity.com/en/?p=3732)
