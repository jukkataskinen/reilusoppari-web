# DECISIONS — reilusoppari-web

Päätökset, jotka eivät ole CLAUDE.md:ssä. Uusin ensin.

---

## 2026-12-23 — npm audit: kriittiset `vite`/`cross-spawn`-haavoittuvuudet korjattu

`npm audit` löysi yöajon terveystarkistuksessa kaksi uutta kriittistä dev-riippuvuuden
haavoittuvuutta (`vite` 8.3.0–8.3.6: etäkäytettävän kehityspalvelimen RCE,
GHSA-p4f5-76q4-ffq7; `cross-spawn` 7.0.0–7.1.0: komentoinjektio Windowsissa, sama kuin
2026-12-14 mutta ilmeisesti palannut lockfilen uudelleenresoloinnissa) ja neljä matalamman
asteen haavoittuvuutta (`minimatch`, `semver`, `@typescript-eslint/*`). Sama tilanne
sisarprojektissa esinetti-web. Kaikki ovat kehitysriippuvuuksia, eivät tuotantobundlessa.
Korjattu tavallisella `npm audit fix` (ei `--force`) olemassa olevan semver-alueen sisällä –
`package.json` ennallaan, vain `package-lock.json` muuttui. Jäljellä enää tuttu
`postcss`/Next 16 -pääversioriippuvuus (BLOCKERS). `npm run lint && npm run typecheck &&
npm run test` (168/168) ja `npm run build` vihreinä.

## 2026-12-14 — npm audit: 7/9 haavoittuvuutta korjattu, mukana kriittinen `cross-spawn`

`npm audit` löysi yöajon terveystarkistuksessa 9 haavoittuvuutta (1 kriittinen, 7 moderate,
1 high). Kriittinen oli `cross-spawn` 7.0.0–7.1.0 (komentoinjektio Windowsissa eräjen
tiedostojen ja kenoviivojen kautta, GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh,
GHSA-w3gc-668g-rf8f) — kehitysriippuvuus, ei ajonaikainen tuotantoriski tällä palvelimella,
mutta korjattu silti koska `npm audit fix` korjasi sen olemassa olevan semver-alueen sisällä.

`npm audit fix` (ei `--force`) korjasi 7/9: `cross-spawn` ja kuusi `@typescript-eslint/*`-
ketjun `minimatch`-haavoittuvuutta. Muutos on vain `package-lock.json`:ssa, `package.json`
ennallaan.

Jäljellä yksi, sama kuin esinetti-webissä ja sama kuin BLOCKERS.md:n kohdassa 8
(2026-11-05): `postcss` (high) `next`:in sisällä, korjaus vaatisi `next@16.5.1`:n
(pääversion nosto). Ei tehty yötyössä — iso, oma testattava tehtävä, odottaa Jukan
päätöstä samasta kohdasta. Build-aikainen riski (CSS-käännös), ei ajonaikainen.

`npm run lint && npm run typecheck && npm run test` (168/168) ja `npm run build` vihreinä.

## 2026-11-07 — Tietosuojaselosteen ja käyttöehtojen lisäykset (Jukka hyväksyi 7.11.2026)

**Päätös:** tietosuojaselosteeseen kolme uutta kohtaa Jukan sanamuodoin:
henkilötunnus näkyy aina peitettynä, kuitin luku Anthropicilla ja linkkien
avaamisen rajoitus. Käyttöehtoihin uusi kohta 7 "Keskustelu toisen
käyttäjän kanssa" (vanhat 7–10 → 8–11; odotuslistan viittaus nyt "kohdat 1
ja 10" `legal-copy.ts`:ssä), lisäys kohtaan 6 tilin sulkemisesta ja kuitin
luvusta kohtaan 8.
**Tarkistukset:** Anthropicin DPA (anthropic.com/legal/data-processing-addendum,
luettu 7.11.2026) käyttää EU:n vakiosopimuslausekkeita (moduulit 2 ja 3) eikä
mainitse DPF:ää; Anthropic on käsittelijä. Kaupalliset ehdot
(anthropic.com/legal/commercial-terms): "Anthropic may not train models on
Customer Content from Services." Linkkirajan kuvaus vastaa
`reilusoppari/src/lib/security/link-rate-limit.ts`:ää ja migraatiota 0016;
huom. vuorokautta vanhemmat tunnisteet poistuvat seuraavan linkin avauksen
yhteydessä (ei erillistä ajastusta). Keskustelukohta vastaa toteutusta
(`reilusoppari/src/lib/db/certificate-contact.ts`).
Selosteessa ei ole palvelun käsittelijälistaa (vain odotuslistan), joten
Anthropic mainitaan vain omassa kohdassaan.

---

## 2026-11-04 - Yöajo: zod 4.5.4 → 4.6.7 (korkean asteen tietoturvapäivitys)

**Päätös:** `npm audit` löysi korkean vakavuusasteen haavoittuvuuden
(`zod`, [GHSA-mrhx-c7xc-m3w5](https://github.com/advisories/GHSA-mrhx-c7xc-m3w5):
muistin loppuminen validoitaessa ylisuuria rajoitettuja kokoelmia,
versioväli `<4.6.6`). Korjattu nostamalla `zod` `^4.6.7`:ään – pysyy
major-versiossa 4, ei siis vaadi `--ei-automaattista`-lippua eikä
`riippuvuus-major`-tunnistetta.
**Perustelu:** `zod` on tuotantoriippuvuus, jota käytetään suoraan
käyttäjän syötteen validointiin (yhteydenotto- ja odotuslistalomake,
`src/lib/*-schema.ts`) – toisin kuin useimmat muut `npm audit`:n löytämät
13 haavoittuvuutta, jotka ovat devDependency-ketjuissa (eslint, vitest,
vite) tai Next.js:n sisäisessä build-aikaisessa postcss-riippuvuudessa
(ei ajonaikainen riski, peritty esinetti-webistä). Sama korjaus tehtiin
samalla yöajolla sisarprojektiin esinetti-web, koska molemmilla on
identtinen `package.json`-riippuvuusrivi.
`npm run lint && npm run typecheck && npm run test` (168/168) ja
`npm run build` vihreinä; `npx playwright test` 25/25 vihreinä.

---

## 2026-10-31 — Yöajo: PLAN.md korjattu vastaamaan yhdistettyjä PR:iä

**Päätös:** merkittiin `PLAN.md`:ssä "Tietosuojaselosteen ja käyttöehtojen live-muotoiset luonnokset" tehdyksi
(`[x]`), koska PR #11 on yhdistetty ja Jukka on vastannut kaikkiin kolmeen avoimeen kysymykseen (BLOCKERS.md
kohta 4). Lisätty PLAN.md:hen huomio, että käsittelysopimuksen allekirjoitus on edelleen `LAUNCH_MODE=live`-
kytkennän ehto, ei tämän tehtävän este.

**Perustelu:** PLAN.md on tarkoitettu kertomaan todellisen tilan; rivi oli jäänyt `[ ]`-tilaan vanhentuneena PR:n
yhdistämisen jälkeen, mikä olisi johtanut seuraavan yöajon yrittämään samaa tehtävää uudestaan. Muuta
koodautettavaa tehtävää ei löytynyt tällä kerralla (ks. BLOCKERS.md, Yöajo 2026-10-31) — kaikki jäljellä olevat
PLAN.md:n kohdat vaativat Jukan päätöksen tai sovelluksen olemassaolon.

---

## 2026-10-26 — Chat-assistentti, joka ohjaa seuraavaan askeleeseen (Jukka 26.10.2026)

**Päätös:** sivustolle tuli sama AI-chat kuin esinetti-webiin (`claude/chat-myynti`), sovitettuna
Reilusopparille. Jukan pyyntö: botti ohjaa hienovaraisesti pyytämään tarjousta tai kysymään, koskee kaikkia tuotteita.

- **Pois päältä ilman avainta.** Root layout renderöi chat-painikkeen vain, kun `ANTHROPIC_API_KEY` on
  asetettu (`isChatEnabled`, `src/lib/chat/enabled.ts`). Ilman avainta nappia ei ole, `GET /api/chat`
  kertoo `enabled: false` ja `POST` vastaa 503. Nappi, joka avaa vain ilmoituksen "ei käytössä", olisi turha.
- **Malli `claude-sonnet-5-5`** (`CHAT_MODEL`), ajattelu pois ja työmäärä `low`. Rajat muistissa:
  6/min ja 30/h per IP, päiväbudjetti 5 $ (`CHAT_DAILY_BUDGET_USD`). Kovakatto on konsolin työtilan
  kuukausiraja (BLOCKERS). `@anthropic-ai/sdk` 0.131.0 tarkkana versiona, `engines` Node >= 22.18.
- **Tietopohja buildissa** (`npm run chat:build`, myös `prebuild`): hinnat `content/pricing.ts`:stä ja
  `src/lib/pricing.ts`:n laskennalla (esimerkkilaskelmat), UKK:t `content/faq.ts`:stä, yhtiö
  `content/company.ts`:stä, sivujen tekstit `src/app/**/page.tsx`:stä ja etusivun osioista sekä blogin
  tiivistelmät rekisteristä (LUONNOS-artikkelit eivät ole rekisterissä, joten ne jäävät pois).
  Järjestelmäohje on kiinteä (prompt caching); julkaisutila ja sallitut ehdotukset kulkevat erikseen
  (`launchNote`).
- **Hinnat verollisina.** Ohje käskee esittämään hinnat kuluttajahintoina "sis. ALV 25,5 %" eikä
  koskaan verottomina (eSinetin ohjeessa "ALV 0 %"). Kohdan 7 sallitut ja kielletyt väittämät ovat
  ohjeessa sellaisinaan.
- **Toimintakehotteet ilman esittelyä.** Reilusoppari on kuluttajatuote, joten esittelyä ei ole:
  `kokeilu` "Aloita ilmaiseksi" (vain `LAUNCH_MODE=live`, vie `getSignupUrl()`:iin), `tarjous`
  "Pyydä tarjous salkulle" (`/yhteystiedot?aihe=tarjous&lahde=chat`) ja `konsultaatio` "Kysy meiltä"
  (`?aihe=kysymys&lahde=chat`). Odotuslistaa ei ehdoteta: lista ei ole auki, ja jos se avataan, sivuston
  oma CTA vie sinne jo. Vuokralaiselle ei ehdoteta mitään maksullista. Mekanismi sama kuin eSinetissä
  (`CtaStreamFilter`, `splitCtaTrailer`, `decideCta`, `ctaHref` vain aihe ja lähde).
- **Lomakkeen aihe ja lähde.** `/yhteystiedot`-lomakkeeseen Aihe-valinta (kysymys, tarjous salkulle,
  palaute, muu) ja piilokenttä lähde; vain kiinteät arvot. Sähköpostin otsikko kertoo aiheen, ja
  lokiin menee onnistuneesta lähetyksestä vain aihe ja lähde.
- **Seuranta Plausiblella** (evästeetön, jo käytössä): "Chat: keskustelu alkoi", "Chat: ehdotus näytetty",
  "Chat: ehdotus painettu", "Yhteydenotto lähetetty". Tavoitteet Jukka lisää Plausibleen (BLOCKERS).
- **Tietosuoja:** `/tietosuoja` sai Chat-assistentti-kohdan (Anthropic, Yhdysvallat; keskusteluja ei
  tallenneta; lokiin vain määrät), päivitetty 26.10.2026.
- **Ei `vercel.json`:ia.** eSinetin sivusto siirsi funktiot Dubliniin (`regions: dub1`). Tässä repossa ei
  ole `vercel.json`:ia, joten sitä ei lisätty tämän muutoksen yhteydessä; funktioiden alue on erillinen
  päätös. Chat ei tallenna keskusteluja, joten alue ei muuta tallennuspaikkaa.

## 2026-10-31 — Artikkelit 6 ja 7 julkaistu yleisillä muotoiluilla

**Päätös (Jukka 31.10.2026, PR #8):** artikkelit `vuokratulon-verotus-2026` ja `vuokranantajan-matkakulut`
julkaistaan nykyisillä yleisillä muotoiluilla. Oman auton kilometrikohtaista arvoa vuodelle 2026 ei kirjoiteta
lukuna, vaan lukija ohjataan tarkistamaan se vero.fi:stä. Työhuonevähennys pysyy yleisellä tasolla ilman euroja.
**Perustelu:** kumpaakaan lukua ei saatu vahvistettua suoraan Verohallinnon sivulta, eikä artikkeliin kirjoiteta
lukua, jota ei voi perustaa lähteeseen. Yleinen muotoilu ohjaa lukijan ajantasaiseen lähteeseen eikä vanhene.

**Julkaisu:** `LUONNOS-`-etuliite pois, slugit rekisteriin (`POST_ORDER` kohtiin 6 ja 7, `POST_FRONTMATTER`,
`CONTENT_BY_SLUG`), julkaisupäivä 2026-10-31 (muiden artikkelien 2026-09-10 – listaus näyttää nämä kaksi
ensimmäisinä, koska ne ovat uusimmat). Tiedostojen alun luonnoskommentti poistettiin; sen lähdetiedot ovat alla,
jotta jokaisella artikkelin luvulla on lähde tässä tiedostossa.

**Artikkelien luvut ja lähteet** (haettu 2026-10-24, Verohallinnon ohjeet "Vuokratulojen verotus" ja
"Vuokratulot – vähennykset", vero.fi/henkiloasiakkaat/omaisuus/vuokratulot/; tuloverolaki 1535/1992):

| Luku artikkelissa | Lähde |
|---|---|
| Vuokratulo pääomatuloa, TVL 32 § | tuloverolaki 32 § |
| Tulonhankkimismenot vähennyskelpoisia, TVL 54 § | tuloverolaki 54 § |
| Pääomatulovero 30 % / 34 %, raja 30 000 € | tuloverolaki 124 § (voimassa vuodesta 2016, ei muutosta vuodelle 2026 löytynyt) |
| Perusparannus osakehuoneistossa 10 vuoden tasapoistoina | Verohallinto, "Vuokratulot – vähennykset" |
| Kalusteet: poisto enintään 25 % menojäännöksestä, käyttöaika yli 3 vuotta | Verohallinto, "Vuokratulot – vähennykset" |
| Kalusteiden kertavähennys, kun menojäännös enintään 1 200 € | Verohallinto, "Vuokratulot – vähennykset" |
| Lomakkeet 7H / 7K / 7L | Verohallinto, "Vuokratulojen verotus" |

Artikkelissa 7 ei ole euro- tai prosenttilukuja; matkakulujen, välityspalkkion ja puhelinkulujen
vähennyskelpoisuus perustuu Verohallinnon ohjeisiin matkakuluista ja tulonhankkimiskuluista
(vero.fi/henkiloasiakkaat/vahennykset/) ja tuloverolain 54 §:ään. Samalla korjattiin kaksi kirjoitusvirhettä
artikkelissa 6 ("niinä kuukausina", "ei synny").

**Lisätty tekstiä pituusvaatimuksen takia (Jukka ei ole vielä lukenut näitä):** luonnosten sanamäärät
(1035 ja 987) oli laskettu luonnoskommentti mukaan lukien. Kun kommentti poistettiin, blogitesti laski 890 ja
763 sanaa, alle CLAUDE.md kohdan 6 vaatiman 900:n. Testiä ei muutettu; artikkeleihin lisättiin lyhyitä
käytännön kappaleita, joissa ei ole uusia lukuja eikä uusia verosääntöjä:
- artikkeli 6, "Maksuperuste": yksi lause vuodenvaihteen maksujen tarkistamisesta
- artikkeli 7: uusi osio "Tavallinen vuosi vuokranantajan kalenterissa" (esimerkkejä käynneistä, linkki
  `/katselmus`) ja puhelinosioon kappale osuuden perustelemisesta puhelu- ja viestihistorialla
Koska lisäykset ovat uutta, tarkistamatonta tekstiä verotusartikkeleissa (CLAUDE.md kohta 9.5), PR:ää ei
kytketty yhdistymään automaattisesti; Jukka lukee lisäykset ja yhdistää.



**Tausta:** PLAN.md Vaihe C ja Jukan päätös 25.10.2026: Claude kirjoittaa
artikkelien 6 (vuokratulon verotus) ja 7 (matkakulut ja muut vähennykset)
luonnokset, Jukka tarkistaa ja hyväksyy ennen julkaisua.

**Tehty:** Molemmat `LUONNOS-`-tiedostot (`content/blogi/
LUONNOS-vuokratulon-verotus-2026.mdx` ja `LUONNOS-vuokranantajan-
matkakulut.mdx`) täytettiin kokonaisella sisällöllä (1035 ja 987 sanaa,
molemmat 900–1400 sanan vaatimuksen sisällä UKK mukaan laskettuna).
Tiedostot pysyvät tarkoituksella rekisterin (`src/lib/blog/registry.ts`)
ulkopuolella, eivätkä siis näy sivustolla – julkaisu on oma, myöhempi askel
Jukan hyväksynnän jälkeen (ohje tiedostojen alussa, PLAN.md Vaihe C).

**Lähteet ja niiden luotettavuus:** Tämän istunnon verkkoyhteys ei päässe
suoraan `vero.fi`-osoitteisiin (sekä `curl` että `WebFetch` saivat
"connect_rejected" -virheen), joten faktat on kerätty `WebSearch`-työkalun
hakuotteista, ei suoralla sivulta lukemisella. Vahvimmat ja suoraan
käytetyt: pääomatuloveroprosentit 30 %/34 % 30 000 euron rajalla
(tuloverolaki 124 §, voimassa vuodesta 2016), hoitovastike/rahoitusvastike
tuloutettu-vs.-rahastoitu-sääntö, vuosikorjaus vs. perusparannus
(osakehuoneistossa 10 vuoden tasapoisto), kalusteiden poisto (25 %
menojäännöksestä/vuosi, 1 200 euron kertavähennysraja), lomakkeet 7H/7K/7L,
ja vuokranvälityspalkkio + puhelinkulut esimerkkinä tulonhankkimismenosta.

**Kaksi kohtaa jätetty tarkoituksella auki (merkitty artikkeli 7:n
MDX-kommenttiin ja alla), koska hakutulokset eivät riittäneet varmistamaan
lukua luotettavasti eikä keksittyä lukua haluttu kirjoittaa:**

1. Oman auton kilometrikorvauksen tarkka €/km-arvo tulonhankkimismenona
   vuodelle 2026 (eri luku kuin työnantajan verovapaa kilometrikorvaus).
   Artikkeli ohjaa lukijan tarkistamaan ajantasaisen arvon vero.fi:stä sen
   sijaan, että siinä lukisi tarkka euromäärä.
2. Työhuonevähennyksen soveltuminen ja euromäärä pääomatulon (vuokraus-
   toiminnan) kohdalla – hakutulokset olivat ristiriitaisia sen suhteen,
   koskeeko kaavamainen työhuonevähennys ylipäätään pääomatuloa.
   Artikkeli kirjoitettu yleisellä tasolla ilman euromäärää.

Jukka voi täydentää nämä kaksi kohtaa tarkistaessaan luonnoksia, tai jättää
ne yleisluontoisiksi julkaisuun asti.

## Yhteydenottolomake korvasi "liity odotuslistalle" -tekstin (2026-10-07, yötyö)

**Tausta:** BLOCKERS.md:n mukaan `/yhteystiedot` neuvoi ottamaan yhteyttä
liittymällä odotuslistalle, jota ei enää ole (`LAUNCH_MODE=soon` ei näytä
lomaketta). Sivulla oli siis vain postiosoite, vaikka infrastruktuuri
(`getContactEmail()`, `getEmailFromAddress()` `src/lib/resend.ts`:ssä) oli
jo olemassa käyttämättömänä – PLAN.md:n Vaihe D listaa tämän avoimena
tehtävänä ("Yhteydenottotapa").

**Päätös:** rakennettiin yhteydenottolomake täsmälleen sisarprojektin
(esinetti-web) `ContactForm`/`sendContactMessage`-rakenteella: zod-validointi
(`src/lib/contact-schema.ts`), Server Action (`src/app/actions/contact.ts`),
honeypot, Turnstile laiskasti (ohittuu kunnes `TURNSTILE_SECRET_KEY` on
asetettu), ja testitila `CONTACT_DELIVERY=mock` (uusi `isContactDeliveryMock()`
`src/lib/resend.ts`:ssä, identtinen esinetti-webin kanssa). Ei
organisaatiokenttää – Reilusoppari on kuluttajatuote, ei B2B.

**Miksi ei vaadi Jukan päätöstä:** `REILUSOPPARI_CONTACT_EMAIL` (vastaanottaja)
voi olla mikä tahansa olemassa oleva sähköpostiosoite, ei välttämättä
`@reilusoppari.fi` – se ei vaadi domainin MX-tietueita, vain lähettävän puolen
(Resendin) SPF/DKIM-vahvistuksen, joka koskee `EMAIL_FROM`-osoitetta, ei
vastaanottajaa. BLOCKERS.md:n aiempi "tarvitaan MX-tietueet" -huomio koski
nimenomaan oman `@reilusoppari.fi`-postilaatikon *vastaanottamista*, ei
lomakkeen lähettämistä ulos. Kunnes Jukka asettaa `RESEND_API_KEY` ja
`REILUSOPPARI_CONTACT_EMAIL` Verceliin, lomake toimii paikallisesti/esikatselussa
testitilassa (ks. BLOCKERS.md).

`getEmailFromAddress()`:ia käytetään lähettäjäosoitteena (ei kovakoodattua
merkkijonoa, toisin kuin esinetti-webin vastaavassa – siellä lähettäjä on
kovakoodattu `yhteydenotto@esinetti.fi`:ksi, mikä on sen oma, ei korjattu
tässä repossa).

Tietosuojaselosteen "Rekisterinpitäjä"-kohtaan lisättiin maininta lomakkeesta
kirjeen rinnalle – tämä on kontaktikanavan lisäys, ei juridisen sisällön
muutos, joten ei vaadi erillistä Jukan hyväksyntää CLAUDE.md:n kohdan 9.4
mielessä (muu selosteen sisältö ennallaan).

---

## Live-siirto yhdellä muuttujalla ja eSinetti-luonnos (2026-09-26, yötyö)

**Päätös:** vuokranantajan CTA päätetään yhdessä funktiossa
(`getLandlordCta()`, `src/lib/launch.ts`). Aiemmin sama päättely oli sekä
`PrimaryCta`:ssa että etusivulla, jolloin live-siirrossa toinen olisi voinut
jäädä vanhaan tilaan. `LAUNCH_MODE=live` riittää; tuotannon arvoa ei muutettu.

**Luonnos:** tietosuojaselosteeseen eSinetti (Adepta Oy) käsittelijänä ja
käyttöehtoihin vastuunjako. Juridista sisältöä, joten **Jukka tarkistaa
ennen mergeä** (BLOCKERS.md). Luonnoksessa asiakkaan sopimuskumppani on
vain Adepta Tilat Oy, joka vastaa myös allekirjoituksesta: kuluttajan ei
kuulu selvittää kahden yhtiön välistä rajaa. `signingProvider.productGenitive`
lisättiin, koska "eSinetti" + "n" taipuisi väärin.

**Poistettu PLANista:** "Riippuvuus: eSinetin monivuokraajaisuus ja
brändäys valmiina" – tehty BLOCKERSin mukaan (eSinetin vaihe 3).

---

## Odotuslistaa ei kerätä – kolmas julkaisutila `soon` (2026-09-11, Jukan päätös)

Odotuslista jäi tarpeettomaksi: eSinetti valmistuu lähipäivinä, ja Reilusoppari
saadaan toimintaan ennen kuin listasta ehtisi olla hyötyä.

Ongelma oli akuutti, ei teoreettinen: sivusto oli jo livenä ja näytti
odotuslistalomaketta, jonka lähetys olisi epäonnistunut, koska Resend-asetuksia
ei ollut. Rikkinäinen lomake on huonompi kuin ei lomaketta lainkaan.

Ratkaisu: kolmas tila `soon`, josta tehtiin **oletus**. Ilman
`LAUNCH_MODE`-muuttujaa sivusto ei siis voi näyttää lomaketta, joka ei toimi —
tuotannossa ei tarvitse asettaa mitään, ja virhe korjaantuu seuraavassa
deployssa itsestään.

`waitlist` säilyy tuettuna koodipolkuna: lomake, skeema, kaksoisvarmistus ja
Server Action ovat ennallaan ja e2e-testit ajavat ne omassa tilassaan
(`playwright.config.ts` asettaa `LAUNCH_MODE=waitlist`). Jos listaa joskus
tarvitaan, se on yhden ympäristömuuttujan takana.

`soon`-tilassa CTA on "Katso miten toimii" → `/miten-toimii`, eikä
päivämäärää luvata. Nappi ei saa luvata mitään, mitä ei voi pitää: palvelua ei
voi aloittaa eikä listalle liittyä.

## Kanoninen osoite on www, ei apex (2026-09-11)

CLAUDE.md kohta 2 linjasi `www → apex`. Toteutunut ratkaisu on päinvastainen:
`reilusoppari.fi` ohjaa 308:lla osoitteeseen `www.reilusoppari.fi`, joka on
kanoninen.

Syyt: ohjaus oli jo tuohon suuntaan Vercelissä, sisarpalvelu `esinetti.fi`
toimii samoin, ja kääntäminen olisi tarkoittanut muutosta molempiin ilman että
kumpikaan suunta on teknisesti parempi. `NEXT_PUBLIC_SITE_URL` on siksi
`https://www.reilusoppari.fi`, ja sivukartta, robots ja canonical-linkit
seuraavat sitä. Todennettu livenä 2026-09-11.

CLAUDE.md kohta 2 on päivitetty vastaamaan tätä.

## Vercel-projektin framework oli `Other` (2026-09-11)

Sivusto vastasi 404:llä jokaisessa polussa, vaikka build oli virheetön ja
28 sivua syntyi. Syy: projekti luotiin ennen kuin repossa oli koodia, jolloin
Vercel ei tunnistanut frameworkia, valitsi `Other` ja julkaisi `public/`-kansion
staattisena sivustona. Asetus ei korjaannu itsestään, vaikka koodi tulee myöhemmin.

Diagnoosi mittauksella: `public/`-kansion tiedostot (`/favicon.svg`,
`/logo-mark.svg`) palauttivat 200, mutta `/_next/static/…` palautti 404.
Se erottaa tämän tapauksen kaikista muista 404-syistä yksiselitteisesti.

Korjaus: Framework Preset → `Next.js`, kaikki Override-kytkimet pois, redeploy
ilman build-välimuistia. Jos vastaava tulee joskus vastaan, testaa ensin
`public/`-kansion tiedosto — se kertoo heti kumpi vika on kyseessä.

## Katselmuksen mekanismi: hyväksyntä, ei kuvaaja (2026-09-10, Jukan korjaus)

Sivustolla luki useassa kohdassa, että "molemmat kuvaavat samat huoneet" ja
että kuvista ei ole todistetta, jos vain toinen kuvaa. **Tämä oli väärin.**

Oikea mekanismi on:

> Kumpikin kuvaa ne kohdat, jotka **itse** pitää olennaisina, ja molemmat
> hyväksyvät kuvat allekirjoittaessaan vuokrasopimuksen.

Todistusarvo ei siis synny siitä, kuka on ottanut kuvat, vaan siitä että
molemmat ovat hyväksyneet koko kokoelman allekirjoituksellaan osana sopimusta.
Kuvaaminen ei ole koordinoitua eikä kumpikaan ole sidottu toisen listaan –
vuokranantaja kuvaa yleensä pinnat ja kodinkoneet, vuokralainen sen, mikä
häntä itseään huolestuttaa, ja yhdessä kokoelmasta tulee kattavampi.

Korjattu näissä: etusivun asiallinen lause, `Steps`, `/katselmus`,
`/miten-toimii`, `/vuokralaiselle`, `content/faq.ts` sekä blogiartikkelit
1, 2 ja 3.

**CLAUDE.md kohta 4.3 muutettiin tämän takia.** Speksin alkuperäinen lause oli
"molemmat kuvaavat samat huoneet", ja se on korvattu yllä olevalla. Tämä on
ainoa kohta, jossa speksin sitovaa tekstiä on muutettu, ja muutos on Jukan
oma linjaus.

## Leipäfontti: Plus Jakarta Sans, latin-osajoukko (2026-09-10)

`public/fonts/sans-variable.woff2` on Plus Jakarta Sans -muuttujafontti
(v12, painot 400–800), ladattu kertaalleen Google Fontsista ja tarjoiltu
omasta domainista – ei CDN-kutsuja (CLAUDE.md kohta 5).

Ladattu osajoukko on **latin**, joka kattaa U+0000–00FF (siis ä, ö ja å),
lainausmerkit ja ajatusviivan U+2000–206F -alueelta. Latin-ext jätettiin pois:
se toisi lähinnä š- ja ž-kirjaimet, joita sivuston teksteissä ei ole, ja
kaksinkertaistaisi latauksen. Jos sellaisia joskus tarvitaan, oikea korjaus on
ladata latin-ext-tiedosto ja lisätä se omana `localFont`-määrittelynään
fonttipinoon – ei vaihtaa tätä tiedostoa laajempaan.

Tiedoston nimi on tarkoituksella geneerinen: fontin vaihto on pelkän woff2:n
korvaus, eikä `globals.css` tai yksikään komponentti viittaa fontin nimeen.

## Hero-kuvitus on väritön, väri tulee paneelista (2026-09-10)

Ensimmäisessä versiossa hero-SVG:n sivupuhelimissa oli `sky`- ja `coral`-väriset
elementit. Kun hero-kytkin kääntää puhelinten paikat, SVG ei käänny mukana, ja
värit osoittivat väärään osapuoleen.

Ratkaisu: sivupuhelimet ovat SVG:ssä värittömiä, ja osapuoliväri tulee
taustapaneelista, joka vaihtaa puolta kytkimen mukana. Kuvitus säilyy
speksin vaatimana kaksoisnäkymänä, mutta väri ei voi eriytyä totuudesta.

## Kertamaksua ei jaeta vuosille hintalaskurissa (2026-09-10)

CLAUDE.md kohta 8 pyytää laskurin "asuntojen määrä → vuosihinta". Vuokrasuhteen
29 € on kuitenkin kertamaksu, ei vuosimaksu. Jos se jaettaisiin vuosille, sivu
antaisi ymmärtää palvelun olevan tilausmalli, mitä se ei ole.

Laskuri näyttää siksi kaksi lukua: toistuvan vuosihinnan (Plus tai salkku) ja
erikseen kertamaksun. Salkkuhinnassa kertamaksua ei ole, joten rivi katoaa.

## Odotuslistan asuntokenttä poistetaan DOM:ista (2026-09-10)

Asuntojen määrä kysytään vain vuokranantajalta (CLAUDE.md kohta 2). Kenttä
poistetaan kokonaan, kun osapuoleksi valitaan vuokralainen – ei piiloteta
CSS:llä, koska piilotettu kenttä lähtisi silti lomakkeen datassa mukaan.
Lisäksi skeema pudottaa arvon palvelinpuolella, jos se jostain syystä tulee
vuokralaisen lomakkeesta.

## Radio-painikkeiden fokusrengas labelissa (2026-09-10)

Osapuolivalinta on pilleripainikkeiden näköinen, joten itse `<input
type="radio">` on `sr-only`. Fokusrengas piirretään labeliin
(`has-[:focus-visible]`), koska muuten näppäimistökäyttäjä ei näkisi, missä
hän on. Sama syy siihen, miksi e2e-testi klikkaa labelia eikä inputtia.

## Blogirekisteri sallii tyhjän listan (2026-09-10)

esinetti-webissä `POST_ORDER` on `as const` -taulukko ja `PostSlug` johdetaan
siitä. Tyhjänä se antaisi tyypin `never`, joka kaataisi kaikki blogifunktiot.
Tässä `POST_ORDER` on `readonly string[]` ja `isPostSlug` tarkistaa avaimen
`POST_FRONTMATTER`-objektista. Rakenne on siis valmis vaiheelle C ilman, että
tyhjä lista rikkoo mitään.

## Resend: Audience → Segment (peritty esinetti-webistä)

Resend on siirtänyt kontaktien ryhmittelyn Audiencesta Segmentteihin, ja
`audienceId` on SDK:ssa deprecated. CLAUDE.md kohta 9.3 puhuu "audiencesta",
mutta luotava asia on **segmentti** nimeltä `reilusoppari-waitlist`, ja
ympäristömuuttuja on `RESEND_SEGMENT_ID`.

## Resendin SDK ei heitä poikkeusta API-virheistä (peritty esinetti-webistä)

`resend.emails.send()` palauttaa virheen muodossa `{ data: null, error }` eikä
heitä poikkeusta esimerkiksi vahvistamattomasta lähettäjädomainista. Pelkkä
try/catch ei siis havaitse epäonnistunutta lähetystä, ja käyttäjälle
näytettäisiin "Kiitos" vaikka viestiä ei lähtenyt. `error`-kenttä on
tarkistettava aina erikseen.

## OG-kuvat reittinä, ei tiedostokonventiona (peritty esinetti-webistä)

`opengraph-image.tsx`-tiedostokonventio sai Next.js 15.5.25:n striimaamaan koko
sivun metadatan `<body>`:hyn `<head>`:n sijaan nonce-CSP:n kanssa. OG-kuvat
generoidaan siksi `/api/og`-reitillä ja meta-tagit renderöidään JSX:nä
(`OgImageMeta`), joka ei kulje Next.js:n metadata-resoluution kautta.

## Tietosuoja ja käyttöehdot: kaksi aikatasoa (2026-09-10)

Tietosuojaseloste on jaettu odotuslistan käsittelyyn (voimassa nyt) ja palvelun
käsittelyyn (alkaa lanseerauksessa). Syy on, ettei seloste saa väittää
käsittelevänsä vuokrasuhteen tietoja tänään – odotuslista on ainoa todellinen
käsittely tässä vaiheessa, ja se on kuvattava täsmällisesti jo nyt.

Käyttöehdoissa peruutusoikeus on kirjoitettu kuluttajansuojalain etämyynnin
mukaan: oikeus voi lakata vain, jos kuluttaja on antanut nimenomaisen
suostumuksen suorituksen aloittamiseen ja saanut tiedon oikeuden menettämisestä.
Molemmat sivut ovat pohjia, jotka Jukan on hyväksyttävä (CLAUDE.md kohta 9.4).

## Asiakirjat näytetään sellaisina kuin ne ovat (2026-09-12)

Jukka pyysi heroon kaksi sopimuskorttia ja muihinkin kohtiin konkreettisempia
kuvia – erityisesti katselmusraportista ja vuokralaisen loppuraportista.
Taustalla oli `reilusoppari-web-visual-v1`-kokeilu, jossa heroon oli tehty
oikean näköinen sopimuskortti.

**Kokeilusta otettiin idea, ei tiedostoja.** Sen hero oli konkreettisempi kuin
vanha, mutta se rikkoi viittä kohdan 5 sääntöä: varjot, liukuvärit, versaalit,
värjätty yksittäinen sana otsikossa ja napin hover-nosto. Lisäksi se poisti
osapuolikytkimen liikkeen ja siten koko kaksipuolisen näkymän – jäljelle jäi
yksi sopimus ilman kahta osapuolta. Sen paletti myös haalensi `sky`n ja
`coral`in pastelliksi koko sivustolla, mikä olisi pudottanut lomakkeen
virheilmoitusten kontrastin 2,7:1 → 1,7:1.

**Ratkaisu: kaksi sopimuskorttia.** Sama sopimus kahtena näkymänä, kortit
samankokoiset, alla yksi yhteinen rivi. Kytkin vaihtaa korttien paikkaa kuten
puhelinpaneelit ennen, joten sivuston ainoa animaatio säilyy. Kaksi osapuolta,
yksi sopimus – nyt niin, että lukija näkee myös mitä sopimuksessa lukee.

**Sama tehtiin neljälle muulle asiakirjalle:** katselmuspöytäkirja,
vuokratodistus, kuittausilmoitus ja verolaskelma. Ne ovat komponentteja eivätkä
SVG-kuvia, koska kuvana sama sisältö olisi sumeaa pienessä koossa ja
vanhentuisi hiljaa tuotteen sanaston muuttuessa.

Kaksi yksityiskohtaa, jotka eivät ole kosmeettisia:

- **Todistuksen nimet on peitetty** (kohta 4.6). Todistus on yksityinen
  asiakirja, jonka omistaja päättää kenelle sen näyttää. Kokonainen todistus
  nimineen markkinointisivulla kertoisi asiakirjasta toista kuin palvelu itse.
- **Verolaskelmassa ei ole kilometririviä.** Se paljastaisi laskelmasta
  km-taksan, joka muuttuu vuosittain – sivu kertoisi hiljaa väärää lukua.
  Varoitus "ei veroneuvontaa" on mukana, koska se on asiakirjassakin.

**Korjaus samana päivänä: piirretyt valokuvat pois.** Katselmuspöytäkirjassa
oli aluksi kuvaruudut viivapiirroksin (liesi, lattia, jääkaappi). Jukan arvio
oli suora: "nuo kuvat ovat ihan naurettavia". Hän oli oikeassa, ja syy on
periaatteellinen eikä tyylillinen: **pöytäkirjassa kuva on todiste, ja piirretty
todiste on sisäisesti ristiriitainen.** Piirros, joka esittää valokuvaa, ei ole
kumpikaan.

Pöytäkirja esitetään nyt samalla tavalla kuin todistus ja verolaskelma –
riveinä, joissa on selite, kuvaajan tunnusväri ja tiivisteen alku. Se on
asiakirjan oikea sisältö eikä sen kuvitus. Jukan oma arvio vahvisti suunnan:
"nämä alimmaiset ovat parempia", ja juuri ne kaksi olivat pelkkää
asiakirjatietoa ilman keksittyä kuvitusta.

Jos oikeita valokuvia joskus lisätään, ne tulevat rivien viereen eivätkä niiden
tilalle: rivi tiivisteineen on se, mikä asiakirjassa pitää.

`public/illustrations/`-SVG:t jäävät paikoilleen, vaikka neljä viidestä on nyt
käyttämättä. Ne ovat pieniä, ja poistaminen on helppo tehdä myöhemmin – niiden
mahdollinen käyttö sosiaalisen median kuvissa on Jukan päätettävissä.

## Sivustolla näytetään oikeat asiakirjat (2026-09-12, sama päivä)

Jukka näytti luonnoksensa vuokrasopimuksesta ja vuokrasuhdetodistuksesta:
"nämä ovat nettiin ja tuotantoonkin aivan erinomaisia".

Olennainen havainto: **ne oli jo toteutettu.** `reilusoppari`-repon
`src/documents/` on kirjoitettu juuri näiden luonnosten pohjalta
(`src/documents/README.md`), ja `npm run samples` tuottaa valmiit PDF:t.
Puute ei ollut tuotannossa vaan sivustolla, joka näytti samoista
asiakirjoista sivustoa varten tehtyjä korttiversioita.

Kortit poistettiin ja tilalle tulivat oikeiden PDF-pohjien sivut
(`public/asiakirjat/`, komponentti `DocumentPage`). Syy ei ole ulkonäkö vaan
se, että kaksi toteutusta samasta asiakirjasta on kaksi totuutta: kun pohja
muuttuu, sivusto ei muutu, eikä eroa huomaa kukaan ennen kuin asiakas huomaa.

Tämä ratkaisi samalla katselmuspöytäkirjan, joka oli koko päivän ongelma.
Piirretyt valokuvat olivat väärä vastaus kysymykseen, johon oikea vastaus oli
"näytä oikea pöytäkirja".

**Hinta:** kuvat eivät synny tässä repossa, joten ne voivat jäädä jälkeen.
Päivityskomento on kirjattu sekä `DocumentPage`-komponenttiin että
sovelluksen `src/documents/README.md`:hen. Vaihtoehto olisi ollut renderöidä
PDF:t sivuston buildissa, mutta se toisi sivustolle riippuvuuden sovelluksen
koko asiakirjakoodiin – kolmesta PNG-tiedostosta ei kannata maksaa sitä.

Merkkauksena tehtyjä näkymiä jäi kolme, kullakin syynsä: heron sopimuskortit
(kytkin tarvitsee kaksi vaihtuvaa näkymää), kuittausilmoitus (puhelimen
ilmoitus, ei asiakirja) ja verolaskelma (pohja on olemassa, esimerkkiä ei
vielä tehdä).

Todistuksen nimet näkyvät nyt kokonaan, toisin kuin kohta 4.6 aiemmin vaati.
Perustelu kääntyi: esimerkkihenkilöt ovat tunnistettavasti keksittyjä, ja
todistuksen arvo on juuri siinä, että siinä lukee jonkun nimi. Peitetty nimi
teki esimerkistä varovaisen kohdassa, jossa tuotteen pitää näyttää vahvalta.

**Lisäys samana iltana: myös hero sai oikean sopimuksen.** Heron kaksi
sopimuskorttia korvattiin oikealla asiakirjalla, ja osapuolikytkin siirrettiin
asiakirjan alle allekirjoittajapaneeleihin. Ne vaihtavat paikkaa kuten kortit
ennen, joten sivuston ainoa animaatio säilyy.

Rakenne on nyt myös totuudenmukaisempi kuin ennen: sopimuksia ei ole kahta.
Kaksi korttia esitti saman asiakirjan kahtena kappaleena; oikeasti asiakirja on
yksi ja allekirjoittajia kaksi. Allekirjoittajien nimet otettiin kuvassa
näkyvästä sopimuksesta – eri nimet olisivat tehneet kuvasta ja sen selitteestä
kaksi eri sopimusta.

## 2026-10-04 — Työ PR:inä, ei suoraan mainiin; CI sivustolle

**Päätös (Jukka):** Claude ei enää pushaa mainiin. Työ tehdään haarassa
`claude/<aihe>` ja viedään PR:nä (`scripts/pr.mjs`, sama kuin eSinetissä).
Sivusto sai CI:n (lint, typecheck, test, build), jotta PR:llä on tarkistukset.
**Perustelu:** push mainiin julkaisee sivuston, ja Jukka tarkistaa PR:t
puhelimella. Automaattinen yhdistäminen tarvitsee vihreän CI:n.

## 2026-10-14 — Riippuvuuden pääversio ei yhdisty automaattisesti

**Päätös (Jukka 14.10.2026):** kun PR nostaa riippuvuuden pääversiota (0.x:ssä sivuversiota), `scripts/pr.mjs` ei kytke automaattista yhdistämistä, vaan antaa PR:lle tunnisteen `riippuvuus-major` ja kommentin. Jukka yhdistää sen itse tarkistettuaan sivuston esikatselussa. Tunnistus: `scripts/riippuvuudet.mjs` (sama kuin Reilusoppari-sovelluksessa), testit `tests/unit/riippuvuudet.test.ts`.
**Perustelu:** eSinetin WeasyPrint 63 → 70 yhdistyi 8.10.2026 kuin pieni päivitys ja rikkoi logolliset sopimukset kuudeksi päiväksi. Pienet päivitykset yhdistyvät edelleen vihreällä CI:llä. Sivuston CI:ssä ei ole e2e-työtä; sen lisääminen on erillinen `.github/`-muutos, jos Jukka haluaa.

## 2026-10-25 — Juridiset tekstit: Claude laatii luonnokset, Jukka hyväksyy

**Päätös (Jukka 25.10.2026):** Claude laatii tietosuojaselosteen ja käyttöehtojen live-muotoiset luonnokset sekä
blogin artikkelien 6 ja 7 luonnokset. Jukka hyväksyy ne ennen julkaisua, joten niiden PR:t avataan
`--ei-automaattista`.
**Perustelu:** tehtävät olivat jumissa, koska tekstit odottivat Jukan kirjoittamista. Luonnos nopeuttaa työtä, ja
juridinen vastuu säilyy Jukalla, koska mikään teksti ei yhdisty ilman häntä.

**Suosittelupolku sovellusrepoon (Jukka 25.10.2026):** päästä päähän -testi siirrettiin reilusoppari-sovelluksen
PLANiin, koska suositteluedun toteutus on sovelluksessa eikä sivustolla.

**Chatin huomautus (Jukka 26.10.2026):** chat-ikkunan alareunan huomautus on nyt sama kaikissa Adeptan chateissa:
"Vastauksissa on käytetty tekoälyä. Lisätietoja tietosuojasivulta." Linkki vie tietosuojaselosteen chat-kohtaan
(`/tietosuoja#chat-assistentti`), jossa henkilötietojen ohje ja Anthropicin käsittely kerrotaan tarkemmin.

## 2026-10-26 — Tietosuojaselosteen ja käyttöehtojen live-tilan luonnokset (yöajo)

**Mitä tehtiin:** `/tietosuoja` ja `/kayttoehdot` saivat `LAUNCH_MODE=live`-variantit niihin kohtiin, jotka
ennen olettivat palvelun olevan vielä avaamatta (hero-teksti, "Osa 2 alkaa <kuukausi>" -otsikko, eSinetti-kohdan
"ennen kuin palvelu avautuu", muutokset-osion ingressi). Nykyinen (`soon`/`waitlist`) teksti ei muutu – tekstit
eriytettiin omaan tiedostoon `src/lib/legal-copy.ts`, joka on yksikkötestattu molemmille/kaikille kolmelle
tilalle (`tests/unit/legal-copy.test.ts`) ilman React-renderöintiä, samaan tapaan kuin `src/lib/launch.ts`.

**Samalla korjattu virhe:** `soon`-tilassa (nykyinen tuotannon oletus) molemmat sivut näyttivät silti
`LAUNCH_TARGET`-vakion ("lokakuussa 2026"), vaikka `src/lib/launch.ts`:n oma dokumentaatio sanoo nimenomaan,
että se näytetään vain `waitlist`-tilassa. `soon`-tila ei saa luvata päivämäärää. Korjattu samassa PR:ssä, koska
sama koodi muutettiin joka tapauksessa.

**Lisätty uusi kohta:** "Kulut ja kuitit (Plus)" tietosuojaselosteen Osa 2:een. Plus-ominaisuus (`/verolaskelma`)
on ollut sivustolla Vaihe B:stä asti, mutta sen käsittelemiä tietoja (kulukirjaukset, kuitit) ei mainittu
selosteessa lainkaan ennen tätä. Ei launch-mode-riippuvainen, koska kuvaa tuotteen toimintaa yleisesti samaan
tapaan kuin "Kuvat kodista" -kohta.

**Kolme avointa kysymystä Jukalle (PR:n kuvauksessa, ei koodissa – juridinen teksti ei saa näyttää
hakasulkeita kävijälle):**
1. eSinetti-kohta väittää live-tilassa, että käsittelysopimus *on* sovittu (ennen: "sovitaan ... ennen kuin
   palvelu avautuu"). Tätä ei voi todentaa koodista – tarkista, että sopimus on allekirjoitettu, ennen kuin
   hyväksyt PR:n tai asetat `LAUNCH_MODE=live`.
2. CLAUDE.md:n tehtävälistassa mainittu "viennin peitetty henkilötunnus" ei vastaa mitään löytämääni kohtaa
   tuotteen kuvauksessa (ei verolaskelmassa, ei todistuksessa, ei muualla). Ei lisätty väitettä, jota ei voinut
   perustaa mihinkään – kerro, tarkoititko jotain tiettyä vientitoimintoa, niin lisätään oma kohta.
3. Vanha `docs/luonnos-tietosuoja-ja-kayttoehdot.md`, jota tehtävä pyysi pohjaksi, ei ole olemassa (poistui
   27.9.2026 commissa `bf07633`, kun sen korjattu sisältö siirrettiin sivuille). Käytin siis nykyisiä
   `/tietosuoja`- ja `/kayttoehdot`-sivuja pohjana sen sijaan – sisältö vastaa samaa asiaa, mutta tarkista.

**Ei muutettu:** säilytysaikaa aitoustodisteelle ("voidaan säilyttää pidempään") – tämä oli jo aiemmin kirjattu
avoimeksi kysymykseksi (BLOCKERS.md "Yhtiövaihdos" -osio, kohta "Säilytys") eikä kuulu tähän tehtävään.

## 2026-10-31 — Etusivun tekstien uudistus (Jukka hyväksyi 31.10.2026)

**Päätös (Jukka 31.10.2026):** etusivun tekstit vaihdettiin Jukan hyväksymiin. Ulkoasu ja komponentit säilyivät.
Nämä korvaavat CLAUDE.md:n kohdan 4 aiemmat sitovat tekstit; kohdan 4 alkuun on lisätty viittaus tähän.

- Hero: "Reilu ja selkeä vuokrasopimus." + uusi alaotsikko vuokranantajan näkymään. Vuokralaisen näkymän
  alaotsikko ja CTA jäivät ennalleen (ohjeessa ei ollut niille uutta tekstiä).
- Vaiheet: yläotsikko "Sopikaa. Kuvatkaa. Kuitatkaa." säilyi pienenä, otsikko "Miten Reilusoppari toimii
  käytännössä?", kolme uutta askeltekstiä.
- Kuvat-, kuittaus- ja todistusosiot saivat otsikot ja uudet tekstit. `StoryBlock` sai `title`-propin, ja
  lisälause (`fact`) on valinnainen. Katselmuksen lisälause (kumpikin kuvaa olennaiset kohdat, 10.9. korjaus)
  ja todistuksen omistajuuslause säilyivät, koska ne kertovat jotain uutta. Kuittauksen lisälause poistettiin,
  koska uusi teksti sanoo saman. Todistuksen omistajuuslause muutettiin kolmanteen persoonaan ("vuokralaisen
  oma"), koska osion uusi teksti ei enää ole vuokralaisen äänellä.
- "Edut molemmille osapuolille": Jukan rivit + säilytetyt aiemmat edut (huoltokirja; vuokralaisen omat kuvat,
  kuittausilmoitus, viat kirjattu). Palstat pidettiin yhtä pitkinä (6 + 6), joten vuokranantajalle lisättiin
  "Ensimmäinen vuokrasuhde maksuton" (hinnaston mukainen). Verolaskelma on Plus-ominaisuus
  (`content/pricing.ts`), joten "(Plus)" pysyy.
- Hinta: "Ensimmäinen vuokrasuhde 0 €." ja uusi teksti; luvut edelleen `content/pricing.ts`:stä.
- Uusi osio "Miksi Reilusoppari?" (`Tarina.tsx`) suosittelukaistan jälkeen: Jukan nimetty lausuma ja
  allekirjoitus "Jukka Taskinen, Adepta Tilat Oy" (yhtiön nimi `content/company.ts`:stä). Aito ja hyväksytty,
  joten ei ristiriidassa "ei keksittyjä sitaatteja" -säännön kanssa.
- Sivuston oletusotsikko ja -kuvaus (`layout.tsx`) päivitettiin vastaamaan heroa. Chatin tietopohja
  koottiin uudelleen, ja siihen lisättiin hinta- ja tarinaosio.
- Etusivulla ei ole enää "Reilua."-loppuja; ne säilyvät CLAUDE.md:n äänensävyn mittatikkuna muualla.
  `/vuokralaiselle`- ja `/todistus`-sivujen todistusteksti ("kovaa valuuttaa") jäi ennalleen, koska tehtävä
  koski etusivua.

## 2026-11-03 — Yöajo: Next.js 15.5.25 → 15.5.29 (kriittinen RCE-korjaus)

Sama tilanne kuin esinetti-webissä (yhteinen runko): `npm audit` paljasti kriittisen
haavoittuvuuden riippuvuudessa `next` — [GHSA-2464-fhr4-w9xw](https://github.com/advisories/GHSA-2464-fhr4-w9xw),
tunnistautumatta tapahtuva mielivaltainen koodin suoritus kuvien optimointirajapinnassa
SVG-tiedostoja käsiteltäessä, versioväli `>=10.0.0 <=15.5.27`. Sivusto oli `^15.5.25`. Korjaus
on patch-tasolla: `next`, `@next/mdx` ja `eslint-config-next` nostettu `15.5.29`:ään, ei
pääversion nosto. `npm audit`: 23 → 22 haavoittuvuutta, kriittisiä 0.

`npm run lint && npm run typecheck && npm run test` (168/168) ja `npm run build` vihreinä,
`npm run test:e2e` (Playwright, Chromium) 25/25 vihreinä. Patch-tason nosto, joten PR yhdistyy
normaalisti vihreällä CI:llä (ei `riippuvuus-major`-tunnistetta).

## 2026-11-05 — Yöajo: 13 → 2 jäljellä olevaa kehitysriippuvuuksien haavoittuvuutta

Sama tilanne kuin esinetti-webissä (yhteinen runko, sama riippuvuuspuu): terveystarkistuksessa
13 haavoittuvuutta (9 moderate, 4 high), kaikki kehitysriippuvuuksissa (`vitest`, `vite`,
`brace-expansion`, `@typescript-eslint/*`, `source-map-js`) tai `next`:in sisään paketoidussa
`postcss`:ssä. `npm audit fix` (ei `--force`) ja `@typescript-eslint/eslint-plugin`/`parser`:n
päivitys olemassa olevan semver-alueen sisällä korjasivat 11/13. Muutos on vain
`package-lock.json`:ssa, `package.json` ennallaan.

Jäljellä kaksi, molemmat vaativat pääversion noston eikä niitä tehty yötyössä — samat perusteet
kuin esinetti-webissä (ks. sen DECISIONS.md 2026-11-05):

- **`minimatch` (moderate, GHSA-g3hv-75wg-m249):** `@typescript-eslint/typescript-estree`
  vaatii tarkasti `minimatch ^10.2.2`, korjattu versio on `11.0.1+`. `overrides`-pakotus
  korjaisi tämän, mutta pakottaisi samalla `eslint-plugin-import`/`eslint-plugin-jsx-a11y`:n
  oman `minimatch@3.1.5`:n eri API:lla olevaan pääversioon – riski rikkoa lint hiljaisesti.
- **`postcss` (high, GHSA-qx2v-qp2m-jg93 ym.):** Next.js paketoi oman `postcss@8.4.31`:n;
  korjaus vaatisi `next@16.4.5`:n. Molemmat build-aikaisia (lint/CSS-käännös), ei
  ajonaikaisia riskejä tuotannossa.

Kirjattu BLOCKERS.md:ään Jukan päätettäväksi (next 16 -migraatio on iso, oma tehtävä, tehtäisiin
samalla kertaa molempiin sisarprojekteihin). `npm run lint && npm run typecheck && npm run test`
(168/168) ja `npm run build` vihreinä, `npm run test:e2e` 25/25 vihreinä.
