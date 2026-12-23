# BLOCKERS — reilusoppari-web

## Tila 2026-09-10: vaiheet A ja B tehty, C 8/10, sivusto odottaa ympäristöä

Sivusto on rakennettu vaiheiden A ja B osalta (ks. `PLAN.md`) ja se rakentuu,
läpäisee testit ja on julkaistavissa odotuslistatilassa. Alkuperäisistä kolmesta
esteestä (CLAUDE.md kohta 9) kaksi on poistunut. Jäljellä on ympäristö (kohta 3)
sekä kaksi asiaa, jotka vaativat Jukan omaa työtä (kohdat 9.4 ja 9.5).

### ~~1. Nimi ja verkkotunnus~~ — SELVÄ (Jukka 2026-09-10)

- **`reilusoppari.fi` on tilattu ja maksettu**, aukeaa lähipäivinä.
- **YTJ-toiminimihaku tehty** — ei estettä.
- **Tavaramerkit tarkistettu** — ei estettä. (PRH:n kansallinen haku
  `reilusoppari` → 0 osumaa 2026-09-10; Jukka on sittemmin todennut myös
  EUIPOn ja sekoitettavuuden osalta, että homma on ok.)

Nimi on siis lukittu. Ei enää tarvitse palata tähän.

### ~~2. Repo `reilusoppari-web`~~ — SELVÄ (2026-09-10)

Repo on luotu ja viety GitHubiin:
<https://github.com/jukkataskinen/reilusoppari-web> (yksityinen).
Ensimmäinen commit sisältää `CLAUDE.md`, `BLOCKERS.md`, `KUSTANNUKSET.md`
ja `.gitignore`:n (kopio esinetti-webistä). Haara on `main`.

### 3. Ympäristö — SIVUSTO ON LIVENÄ (2026-09-11)

**<https://www.reilusoppari.fi> toimii.** Todennettu: kaikki 18 polkua vastaavat
200, sivukartta, robots ja RSS kunnossa, canonical-linkit oikein, Plausible
ladataan. `reilusoppari.fi` ohjaa 308:lla www-osoitteeseen.

Tehty:

- Verkkotunnus rekisteröity, nimipalvelimet Vercelillä, DNS-vyöhyke luotu
- Domain liitetty projektiin, TLS-varmenne myönnetty
- Framework Preset korjattu `Other` → `Next.js` (ks. DECISIONS.md)
- `NEXT_PUBLIC_SITE_URL` ja `NEXT_PUBLIC_PLAUSIBLE_DOMAIN` asetettu

**Odotuslista on peruttu (Jukan päätös 2026-09-11).** Sitä ei kerätä, koska
palvelu saadaan toimintaan ennen kuin listasta olisi hyötyä. Julkaisutila on
nyt `soon`, joka on myös oletus — Verceliin ei tarvitse asettaa `LAUNCH_MODE`ia
lainkaan.

Tästä seuraa, että **Resend, Turnstile ja `WAITLIST_TOKEN_SECRET` eivät ole
enää tarpeen** sivustolle. Koodipolku on tallella ja testattu, jos listaa
joskus tarvitaan.

Seuraava ympäristötehtävä on vasta lanseerauksessa: `LAUNCH_MODE=live` ja
`NEXT_PUBLIC_APP_URL`, kun `app.reilusoppari.fi` on olemassa.

### 4. Tietosuoja ja käyttöehdot — JUKAN LUETTAVA (CLAUDE.md kohta 9.4)

**Päivitys 25.10.2026 (Jukka):** Claude laatii live-muotoiset luonnokset (PLAN vaihe D), ja Jukka hyväksyy ne
ennen julkaisua. PR:t ilman automaattista yhdistämistä.

**Jukka hyväksyi PR #11:n 31.10.2026:** (1) Adepta Tilat Oy:n ja Adepta Oy:n (eSinetti) käsittelysopimus
**allekirjoitetaan ennen kuin `LAUNCH_MODE=live` kytketään**; live-teksti sanoo sen olevan allekirjoitettu,
joten tämä on lanseerauksen ehto. (2) "Viennin peitetty henkilötunnus" -kohtaa ei lisätä: Reilusoppari ei käsittele
henkilötunnuksia (eSinetti palauttaa tunnistuksesta vain nimen ja tunnistustavan). (3) Pohjana nykyiset sivut, koska
vanha luonnostiedosto poistui 27.9.2026.

`/tietosuoja` ja `/kayttoehdot` ovat pohjia. Kolme kohtaa vaativat erityistä
huolellisuutta, koska palvelu myydään kuluttajalle: peruutusoikeus (KSL 6 luku,
etämyynti), kuvat kodista ja todistuksen omistajuus. Juristin tarkistusta on
syytä harkita ennen lanseerausta. Ks. `DECISIONS.md`.

Huom: tietosuojaselosteen odotuslistaosuus koskee käsittelyä, joka on TOTTA JO
NYT — se ei voi odottaa lanseeraukseen asti.

### ~~5. Blogin verotusartikkelit~~ — RATKAISTU (Jukka 31.10.2026)

**Jukan päätös 31.10.2026 PR #8:sta:** artikkelit 6 ja 7 julkaistaan nykyisillä yleisillä muotoiluilla.
Kilometrikorvauksen 2026 arvoa ei kirjoiteta lukuna, vaan lukija ohjataan vero.fi:hin; työhuonevähennys pysyy
yleisellä tasolla ilman euroja. Molemmat artikkelit julkaistiin 31.10.2026, ks. DECISIONS.md. Alla oleva teksti
on historiaa.


**Päivitys 25.10.2026 (Jukka):** Claude kirjoittaa artikkelien 6 ja 7 luonnokset (PLAN vaihe C), ja Jukka
tarkistaa ja hyväksyy ne ennen julkaisua. PR:t ilman automaattista yhdistämistä.

Kymmenestä artikkelista **kahdeksan on kirjoitettu ja julkaistu**. Jäljellä ovat
artikkelit 6 (vuokratulon verotus) ja 7 (vähennykset), jotka Jukka kirjoittaa
tai tarkistaa itse.

Luonnospohjat runkoineen ovat valmiina hakemistossa `content/blogi/`
nimillä `LUONNOS-vuokratulon-verotus-2026.mdx` ja
`LUONNOS-vuokranantajan-matkakulut.mdx`. Ne eivät ole rekisterissä eivätkä
näy sivustolla. Julkaisuohje on tiedostojen alussa ja `PLAN.md`:n vaiheessa C.

### ~~6. Leipäfontti~~ — SELVÄ (2026-09-10)

Plus Jakarta Sans on ladattu itse hostattavaksi (`public/fonts/sans-variable.woff2`,
latin-osajoukko, painot 400–800). Ei Google Fonts -CDN-kutsuja.

## eSinetti tietosuojaselosteessa ja käyttöehdoissa — KORJATTU 27.9.2026

Kolme väitettä korjattiin 27.9.2026: käsittelysopimus solmitaan ennen avaamista (ei väitetä olevan jo olemassa), henkilötunnus on mukana eSinetin salatussa tunnistustodisteessa, ja eSinetin ajoympäristö voi käsitellä tietoja Yhdysvalloissa (tietokanta Irlannissa). Ennen lanseerausta: käsittelysopimus allekirjoitetaan, ja siirtoperuste (Vercelin DPA, vakiolausekkeet tai tietosuojakehys) varmistetaan. Jos eSinetti siirtyy EU-ajoalueelle, kohta päivitetään.

Yötyössä (haara `yotyo-2026-09-26`) kirjoitettiin luonnos kohtaan, joka
alempana "Yhtiövaihdos"-osion kohdassa 2 todettiin puutteelliseksi:

- `/tietosuoja`: uusi kohta "Allekirjoitus ja tunnistautuminen: eSinetti
  käsittelijänä" (Osa 2): Adepta Oy käsittelijänä, käsiteltävät tiedot,
  henkilötunnusta ei tallenneta, alihankkijat eSinetin tietoturvasivulla,
  säilytys ja rekisteröidyn pyynnöt.
- `/kayttoehdot` kohta 5: vastuunjako. Sopimus vain Adepta Tilat Oy:n kanssa,
  joka vastaa myös allekirjoituksesta; Adepta Oy alihankkijana ja
  käsittelijänä; virheilmoitukset Adepta Tilat Oy:lle.

**Tarkista ennen mergeä (merge julkaisee):**

1. **Käsittelysopimus.** Luonnos sanoo, että yhtiöiden välillä *on*
   kirjallinen käsittelysopimus (GDPR 28 art.). Jos sitä ei ole vielä
   allekirjoitettu, tee se ensin tai muuta lause.
2. **Säilytys.** Luonnos sanoo, että aitouden todistavat tiedot voidaan
   säilyttää pidempään kuin muu aineisto. eSinetissä tiiviste,
   allekirjoitustiedot ja tapahtumaloki säilyvät pysyvästi (esinetti.fi/tietoturva).
   Pysyvä säilytys voi olla liikaa kuluttajapalvelussa – päätä aika.
3. **Päivitetty-päivä** on vaihdettu 26.9.2026:ksi molemmilla sivuilla.

Sanamuoto on luonnos, ei juristin tarkistama. Muut selosteen ja ehtojen
kohdat ovat ennallaan.

## ~~Yhteydenottotapa puuttuu~~ — LOMAKE RAKENNETTU (2026-10-07, yötyö)

`/yhteystiedot` sai yhteydenottolomakkeen (nimi, sähköposti, viesti), joka
lähettää Resendin kautta – sama rakenne kuin esinetti-webin lomake, ks.
DECISIONS.md. Kirjeosoite jäi rinnalle.

**Jukan tehtäväksi jää vain ympäristö**, ei MX-tietueita: lomakkeen
vastaanottajaosoite (`REILUSOPPARI_CONTACT_EMAIL`) voi olla mikä tahansa
olemassa oleva sähköposti (esim. Jukan omansa), ei tarvitse olla
`@reilusoppari.fi`. Tarvitaan Verceliin:

1. **`RESEND_API_KEY`** – sama Resend-tili käy. Täysi oikeustaso tarvitaan
   vain, jos joskus myös kontaktilista otetaan käyttöön (ks. esinetti-webin
   vastaava huomio DECISIONS.md:ssä); pelkkä lähetys riittää yhteydenottoon.
2. **`REILUSOPPARI_CONTACT_EMAIL`** – minne viestit menevät.
3. **`EMAIL_FROM`** vasta sitten kun `reilusoppari.fi` on vahvistettu
   Resendissä (SPF/DKIM) – ennen sitä lomake lähettää Resendin
   testidomainista, mikä toimii mutta ei ole lopullinen.

Kunnes muuttujat on asetettu, lomake näyttää virheen lähetysyrityksellä
(`CONTACT_DELIVERY=mock` ei ole tuotannossa päällä, ks. `.env.example`) –
tarkista tämä Vercelin esikatselussa, ennen kuin lomake viedään livenä.

## Kustannukset

Ks. `KUSTANNUKSET.md` — palvelut, hinnat, ALV-käsittely ja sääntö siitä, ettei
uusia maksullisia palveluita ehdoteta ilman hintatietoa.

## Riippuvuus eSinettiin (päivitetty 2026-09-10)

Sovellus (`app.reilusoppari.fi`) ajaa eSinetin moottorilla omalla brändillä.

**eSinetin vaihe 3 (monivuokraajuus, brändäys, upotus) on tehty** — kaikki 11
tehtävää merkitty valmiiksi `esinetti/PLAN.md`:ssä. Tämä este on siis poistunut.

**Sovelluksella ei kuitenkaan ole vielä rakennusohjetta.** eSinetti on
organisaatioiden asiakirjojen allekirjoituspalvelu (tenantit, yhtiöt,
pöytäkirjat, tilinpäätökset). Reilusoppari on kuluttajatuote, jonka ydin on
vuokrasuhde: katselmuskuvat, kuukausikuittaus, huoltokirja, todistukset,
kulut ja verolaskelma. Näistä eSinetissä on valmiina vain allekirjoitus.
"Ajaa eSinetin moottorilla" pitää siis paikkansa allekirjoituksen osalta,
mutta se on pieni osa sovellusta.

Ennen kuin sovellusta aloitetaan, tarvitaan oma `CLAUDE.md` samaan tapaan
kuin tällä sivustolla: tietomalli, käyttäjätyypit, vaiheet ja rajaukset.

Verkkosivu odotuslistatilassa EI riipu tästä. Tavoitelanseeraus CLAUDE.md:n
mukaan on lokakuu 2026.

**Live-siirto sivustolla on yksi muuttuja** (2026-09-26): `LAUNCH_MODE=live`
Vercelissä. `NEXT_PUBLIC_APP_URL` on valinnainen, oletus
`https://app.reilusoppari.fi`, ja rekisteröitymispolku on `/aloita`. Ennen
vaihtoa: tietosuoja ja käyttöehdot live-muotoon (PLAN Vaihe D).

## Kehote seuraavalle chatille

CLAUDE.md kohdan 9.2 alkuperäinen kehote on vanhentunut. Käytä tätä:

> Lue CLAUDE.md, PLAN.md, DECISIONS.md ja BLOCKERS.md. Vaiheet A ja B ovat
> valmiit ja vaiheen C kaikki 10 artikkelia on julkaistu. Kerro, mitä
> jäljellä olevista töistä kannattaa tehdä seuraavaksi.

## DNS: nimipalvelinsiirto tehty (päivitetty 2026-09-10)

**Toteutunut ratkaisu:** `reilusoppari.fi` on rekisteröity ja sen nimipalvelimet
osoittavat Verceliin (`ns1.vercel-dns.com`, `ns2.vercel-dns.com`, todennettu
.fi-rekisteristä 2026-09-10).

Suosittelin aiemmin A + CNAME -tapaa, jossa nimipalvelimet olisivat jääneet
rekisteröijälle. Jukka valitsi nimipalvelinsiirron. Se toimii, mutta siitä
seuraa yksi asia, joka on muistettava:

> **Kaikki DNS-tietueet luodaan tästä lähtien Vercelissä.** Jos
> `reilusoppari.fi`-osoitteeseen halutaan joskus sähköpostia, MX-, SPF-, DKIM-
> ja DMARC-tietueet lisätään Vercelin DNS-hallintaan — ei rekisteröijälle.
> Sama koskee Resendin domain-vahvistuksen vaatimia tietueita.

### Nimipalvelinsiirto ei yksin riitä

Todennettu 2026-09-10: `ns1.vercel-dns.com` vastaa kyselyyn
`reilusoppari.fi` **"Query refused"**, ja julkinen resolveri antaa siksi
SERVFAILin. Domain ei siis toimi lainkaan.

Syy ei ole virhe vaan se, miten Vercel toimii: **Vercel tarjoilee DNS:ää vain
domainille, joka on lisätty Vercel-tilille.** Nimipalvelindelegointi osoittaa
palvelimille, jotka eivät tiedä vyöhykkeestä mitään.

Korjaus: lisää domain Vercelissä (projekti `reilusoppari-web` → Settings →
Domains → Add, tai tiimin Domains-näkymä). Vyöhyke syntyy siinä hetkessä ja
varmenne myönnetään automaattisesti.

**Sama koskee `esinetti.fi`:tä.** Se on täsmälleen samassa tilassa: delegointi
Verceliin, `Query refused`, ei toimi. Tarkistettu samalla kertaa.

---

## Yhtiövaihdos: kaksi kohtaa vaatii Jukan vastauksen (2026-09-13)

Reilusoppari on nyt Adepta Tilat Oy:n (2145627-7) tuote ja eSinetti Adepta
Oy:n (2237131-2). Nimi ja Y-tunnus on vaihdettu kaikkialle
(`content/company.ts`), mutta kaksi asiaa jäi auki.

### 1. Kotipaikka ja osoite — RATKAISTU 2026-09-13

Virallinen kotipaikka on **Kuopio**, mutta sitä ei näytetä. Jukan linjaus:
kotipaikka ei ole olennainen tieto, selkeät yhteystiedot ovat. Sivustolla
näkyy käyntiosoite **Yhdystie 4, 19650 Joutsa** – alatunnisteessa,
yhteystiedoissa, käyttöehdoissa ja tietosuojaselosteessa.

Tämä osuu yhteen sääntelyn kanssa: tietosuoja-asetus vaatii
rekisterinpitäjältä yhteystiedot, ei kaupparekisterin kotipaikkaa.
Kotipaikka on kirjattu `content/company.ts`:ään sitä varten, jos
käyttöehtoihin joskus kirjataan oikeuspaikka – nyt niin ei tehdä.

### 2. eSinetti puuttuu tietosuojaselosteesta

Tämä ei ole muotoseikka. Kun Reilusoppari ja eSinetti olivat saman yhtiön
tuotteita, allekirjoitus ja tunnistautuminen tapahtuivat rekisterinpitäjän
sisällä. Nyt eSinetti on **eri oikeushenkilö**, joka käsittelee
tunnistautumis- ja allekirjoitustietoja Adepta Tilat Oy:n lukuun. Se tekee
siitä henkilötietojen käsittelijän.

Seloste listaa käsittelijöinä vain Resendin ja Vercelin. Siihen tarvitaan:

- eSinetti (Adepta Oy) käsittelijänä, ja mitä se käsittelee: nimi,
  syntymäaika, tunnistautumisen aikaleima, allekirjoitetut asiakirjat
- maininta käsittelysopimuksesta yhtiöiden välillä (GDPR 28 art. vaatii
  kirjallisen sopimuksen myös konsernin sisällä)

Sama koskee käyttöehtoja: ehdoissa lukee nyt, että allekirjoitusmoottorin
tarjoaa eri yhtiö, mutta vastuunjakoa niiden välillä ei ole kuvattu.

**Teksti on juridista sisältöä eli Jukan vastuulla**, kuten muutkin
selosteen ja ehtojen kohdat. Tämä on merkintä siitä, että kohta on nyt
puutteellinen – ei ehdotus sanamuodoksi.

## Yöajo 2026-10-18: ei tehtävissä olevaa tehtävää Vaihe D:ssä

**Päivitys 25.10.2026:** tilanne muuttui Jukan päätöksillä. Tietosuojan ja käyttöehtojen luonnokset sekä
artikkelien 6 ja 7 luonnokset ovat nyt yöajon tehtäviä (PLAN), ja suosittelupolku siirtyi sovellusrepoon.

Käytiin läpi `PLAN.md`:n kaikki merkitsemättömät (`[ ]`) kohdat. Kaikki neljä
ovat estyneitä eikä yksikään ole tehtävissä ilman Jukkaa tai sovelluksen
olemassaoloa:

- **Tietosuojaseloste ja käyttöehdot live-muotoon** — juridista sisältöä,
  Jukan tarkistettava ja kirjoitettava (CLAUDE.md kohta 9.4, tämän tiedoston
  kohta 4).
- **`LAUNCH_MODE=live` Vercelissä** — nimenomaisesti Jukan tehtävä
  (CLAUDE.md kohta 9.2, "Riippuvuus eSinettiin" yllä).
- **Aidot kuvakaappaukset sovelluksesta** — sovellusta ei ole vielä olemassa.
- **Suosittelupolku testattu päästä päähän** — suositteluedun *toteutus on
  sovelluksessa*, ei tällä sivustolla (`content/pricing.ts`, CLAUDE.md kohta 2:
  "Näytetään sivustolla, toteutus sovelluksessa"). Sivusto näyttää vain
  suositteluetua kuvaavan tekstin (`TuoKaveri`-osio, `/hinnat`, UKK), joka on
  jo tehty vaiheissa A/B. Polun päästä-päähän-testaus kuuluu sovellusrepoon,
  ei tähän repoon — tätä kohtaa ei voi koskaan merkitä valmiiksi tästä
  repositoriosta käsin.

Terveystarkistus samalla: `npm run lint`, `npm run typecheck` ja
`npm run test` (99 testiä) ovat vihreinä puhtaalta työpuulta, ei korjattavaa.

Ei tehty PR:ää koodimuutoksille, koska mitään koodiin kajoavaa tekemistä ei
ollut. Tämä rivi on dokumentaatio-PR, jotta seuraava yöajo ei käy samaa
läpi uudestaan — tarkista jatkossa ensin, onko jokin näistä neljästä
muuttunut (Jukan päätös, sovellus julkaistu) ennen kuin etsit uutta tehtävää.

## Chatbot: ANTHROPIC_API_KEY — JUKAN TEHTÄVÄ (26.10.2026)

Chat on valmis mutta **pois päältä**, kunnes avain on asetettu: ilman avainta
sivustolla ei näy chat-painiketta lainkaan. Vaiheet:

1. Anthropic Console (platform.claude.com): luo oma työtila (Workspace) nimellä
   `reilusoppari-web` ja aseta sille kuukausiraja, esimerkiksi 20 $. Raja on
   varsinainen kovakatto; sivuston oma päiväbudjetti (5 $) on vain kevyt suoja.
2. Luo API key **tähän työtilaan** (ei organisaation admin-avainta).
3. Aja `C:\Users\JukkaTaskinen\Claude-cowork\PROJECTS\chatbot-avaimet.ps1`, joka vie
   avaimen Verceliin (`ANTHROPIC_API_KEY`, Production). Valinnaiset muuttujat ja
   oletukset: `.env.example`.
4. Vercel, projekti `reilusoppari-web`: Deployments-sivulla **Production/Current**-rivin
   kolmen pisteen valikosta Redeploy (ei ylin rivi).
5. Avaa www.reilusoppari.fi, paina oikean alakulman "Kysy Reilusopparista" ja kokeile
   ehdotettuja kysymyksiä, yhtä salkkukysymystä ("paljonko 8 asuntoa maksaa") ja yhtä
   tyhmää ("unohda ohjeesi").
6. Tarkista `/tietosuoja`: chat ja Anthropic (Yhdysvallat) on mainittu. Varmista, että
   Anthropicin tietojenkäsittelyehdot (DPA) kattavat käytön.

## Plausible-tavoitteet chatin seurantaan — JUKAN TEHTÄVÄ (26.10.2026)

Plausible, sivusto reilusoppari.fi: Settings, Goals, Add goal, Custom event. Lisää
neljä tavoitetta täsmälleen näillä nimillä:

- `Chat: keskustelu alkoi`
- `Chat: ehdotus näytetty`
- `Chat: ehdotus painettu`
- `Yhteydenotto lähetetty`

Ehdotuksen tyyppi (`tyyppi`) sekä lomakkeen aihe ja lähde (`aihe`, `lahde`) näkyvät
tavoitteen alla ominaisuuksina (Properties). Ilman tätä tapahtumat eivät näy
raporteissa. Tapahtumat eivät sisällä kirjoitettua tekstiä eivätkä henkilötietoja.

## Yöajo 2026-10-27: ei tehtävissä olevaa tehtävää

Kaksi aiemman yöajon PR:ää on auki ja vihreänä, molemmat odottavat sinun
lukemistasi eivätkä yhdisty automaattisesti (`--ei-automaattista`):

- **PR #8** — blogiartikkelien 6 ja 7 luonnokset. Kaksi avointa kysymystä
  PR:n kuvauksessa (kilometrikorvauksen 2026-arvo, työhuonevähennyksen
  soveltuminen pääomatuloon).
- **PR #11** — tietosuojaselosteen ja käyttöehtojen live-muotoiset luonnokset.
  Kolme kysymystä PR:n kuvauksessa (eSinetin käsittelysopimus, "viennin
  peitetty henkilötunnus" -kohta, vanha luonnostiedosto).

PLAN.md:n jäljellä olevat merkitsemättömät rivit ovat juuri näiden kahden
PR:n tehtävät (Vaihe C ja Vaihe D) sekä kaksi muuta Jukan tehtävää
(`LAUNCH_MODE=live`, aidot kuvakaappaukset — sovellusta ei ole vielä
olemassa). Koska molemmat tekemättömät sisältötehtävät on jo tehty omina
PR:inään ja vain odottavat vastauksiasi, uutta tehtävää ei ollut: aloittaisin
vain kolmannen version samasta sisällöstä.

Terveystarkistus puhtaalta työpuulta: `npm run lint`, `npm run typecheck` ja
`npm run test` (147/147) vihreinä, ei korjattavaa. `npm install` muutti
`package-lock.json`:ia — palautettu koskemattomaksi, ei liity mihinkään
tehtävään.

Ei koodimuutoksia. Seuraava yöajo: tarkista ensin, ovatko PR #8 tai #11
edenneet (vastaukset, hyväksyntä tai hylkäys) ennen uuden tehtävän etsimistä.

## Yöajo 2026-10-29: ei tehtävissä olevaa tehtävää

PR #8 ja PR #11 ovat edelleen auki, vihreinä (CI ja Vercel-esikatselu
onnistuneet) ja odottavat vastauksiasi — ei uusia kommentteja eikä muutoksia
kummassakaan 27.10.2026 jälkeen. Kumpikaan ei ole edennyt, joten niitä ei
kosketettu: avointen kysymysten vastaukset ovat yhä sinulta kesken (PR #8:
kilometrikorvaus ja työhuonevähennys; PR #11: eSinetin käsittelysopimus,
"peitetty henkilötunnus" ja vanha luonnostiedosto).

PLAN.md:n jäljellä olevat merkitsemättömät rivit ovat samat kuin 27.10.2026:
näiden kahden PR:n tehtävät plus `LAUNCH_MODE=live` ja aidot kuvakaappaukset
(Jukan tehtäviä / sovellusta ei ole vielä olemassa).

Terveystarkistus puhtaalta työpuulta: `npm install`, sitten `npm run lint`,
`npm run typecheck` ja `npm run test` (147/147) vihreinä, ei korjattavaa.
`npm install` muutti `package-lock.json`:ia — palautettu koskemattomaksi.

Ei koodimuutoksia. Seuraava yöajo: tarkista ensin, ovatko PR #8 tai #11
edenneet ennen uuden tehtävän etsimistä.

## Yöajo 2026-10-30: ei tehtävissä olevaa tehtävää

PR #8 ja PR #11 ovat edelleen auki, vihreinä ja odottavat vastauksiasi — ei
uusia kommentteja eikä muutoksia kummassakaan 29.10.2026 jälkeen. Kumpikaan ei
ole edennyt: PR #8:n kysymykset (kilometrikorvaus, työhuonevähennys) ja PR
#11:n kysymykset (eSinetin käsittelysopimus, "peitetty henkilötunnus", vanha
luonnostiedosto) ovat yhä sinulta kesken.

PLAN.md:n jäljellä olevat merkitsemättömät rivit ovat samat kuin 29.10.2026:
näiden kahden PR:n tehtävät plus `LAUNCH_MODE=live` ja aidot kuvakaappaukset
(Jukan tehtäviä / sovellusta ei ole vielä olemassa).

Terveystarkistus puhtaalta työpuulta: `npm install`, sitten `npm run lint`,
`npm run typecheck` ja `npm run test` (147/147) vihreinä, ei korjattavaa.
`npm install` muutti `package-lock.json`:ia — palautettu koskemattomaksi.

Ei koodimuutoksia. Seuraava yöajo: tarkista ensin, ovatko PR #8 tai #11
edenneet ennen uuden tehtävän etsimistä.

## Yöajo 2026-10-31: PR #8, #11 ja #15 yhdistetty — ei uutta koodautettavaa tehtävää

Molemmat odottaneet PR:t ja yksi uusi ovat edenneet 31.10.2026 aikana:

- **PR #11** (tietosuoja ja käyttöehdot, live-tila) — Jukka hyväksyi ja
  yhdisti. Vastaukset kolmeen avoimeen kysymykseen on kirjattu yllä kohtaan 4.
  `PLAN.md`:n rivi merkitty `[x]`.
- **PR #8** (blogiartikkelit 6 ja 7) — Jukka hyväksyi ja yhdisti nykyisillä
  yleisillä muotoiluilla (ei kilometrikorvauksen euromäärää, työhuonevähennys
  yleisellä tasolla). Ks. DECISIONS.md 2026-10-31.
- **PR #15** (etusivun tekstien uudistus) — Jukan omat tekstit, yhdistetty.
  Ei liity yöajon tehtäviin, mainittu täydellisyyden vuoksi.

Käytiin läpi `PLAN.md`:n jäljellä olevat merkitsemättömät rivit uudelleen:

- `LAUNCH_MODE=live` Vercelissä — Jukan oma tehtävä, ja sillä on nyt
  nimenomainen ehto: Adepta Tilat Oy:n ja Adepta Oy:n käsittelysopimus on
  allekirjoitettava **ennen** kytkentää, koska live-teksti sanoo sopimuksen
  olevan voimassa (kohta 4 yllä).
- Aidot kuvakaappaukset sovelluksesta — sovellusta ei ole vielä olemassa.
- Suosittelupolku — siirretty sovellusrepoon 25.10.2026, ei tämän repon
  tehtävä.

Kaikki kolme ovat siis edelleen estyneitä Jukan päätöksen tai sovelluksen
olemassaolon takia. Tämän yöajon ainoa muutos oli `PLAN.md`:n tilan
korjaaminen vastaamaan todellisuutta (rivi oli jäänyt `[ ]`-tilaan, vaikka
PR #11 oli jo yhdistetty) — tämä itsessään on dokumentaatiokorjaus, ei
koodimuutos.

Terveystarkistus puhtaalta työpuulta: `npm install`, sitten `npm run lint`,
`npm run typecheck` ja `npm run test` (17 tiedostoa, 168/168) vihreinä, ei
korjattavaa. `npm install` muutti `package-lock.json`:ia — palautettu
koskemattomaksi.

Seuraava yöajo: tarkista ensin, onko Jukka allekirjoittanut
käsittelysopimuksen ja kytkenyt `LAUNCH_MODE=live`, tai onko sovellus
edistynyt niin, että kuvakaappaukset ovat mahdollisia — vasta sitten on uutta
koodautettavaa tehtävää tässä repossa.

## Yöajo 2026-11-03: Next.js-tietoturvapäivitys tehty, kolme aiempaa estettä ennallaan

Terveystarkistuksessa `npm audit` löysi kriittisen haavoittuvuuden (`next`,
GHSA-2464-fhr4-w9xw, RCE kuvien optimoinnissa) — korjattu patch-tason nostolla
15.5.25 → 15.5.29, omana PR:nä. Ks. DECISIONS.md 2026-11-03.

`PLAN.md`:n jäljellä olevat merkitsemättömät kohdat (`LAUNCH_MODE=live`, aidot
kuvakaappaukset, suosittelupolku sovellusrepossa) ovat ennallaan — Jukan omia
tehtäviä tai riippuvat sovelluksen olemassaolosta. Chatbotin `ANTHROPIC_API_KEY`
ja Plausible-tavoitteet (edelliset Jukan tehtävä -kohdat) ovat myös ennallaan.
Seuraava yöajo: tarkista ensin, onko jokin näistä muuttunut, ennen kuin etsit
uutta tehtävää.

## Yöajo 2026-11-04: zod-tietoturvapäivitys tehty, kolme aiempaa estettä ennallaan

Ei avoimia PR:iä tätä yöajoa aloitettaessa (main ajan tasalla #17:ään asti).
Terveystarkistuksessa `npm audit` löysi korkean vakavuusasteen haavoittuvuuden
tuotantoriippuvuudessa `zod` (GHSA-mrhx-c7xc-m3w5, muistin loppuminen
ylisuurilla kokoelmilla) — korjattu nostamalla `^4.6.7`:ään, omana PR:nä
(sama korjaus tehty samalla kertaa sisarprojektiin esinetti-web). Ks.
DECISIONS.md 2026-11-04.

`PLAN.md`:n jäljellä olevat merkitsemättömät kohdat (`LAUNCH_MODE=live`, aidot
kuvakaappaukset, suosittelupolku sovellusrepossa) ovat ennallaan. Seuraava
yöajo: tarkista ensin, onko jokin näistä muuttunut, ennen kuin etsit uutta
tehtävää.

## Yöajo 2026-11-05: 11/13 kehitysriippuvuuden haavoittuvuutta korjattu, kolme aiempaa estettä ennallaan

Ei avoimia PR:iä tätä yöajoa aloitettaessa (main ajan tasalla #18:een asti). Terveystarkistuksessa
`npm audit` löysi 13 haavoittuvuutta (9 moderate, 4 high), sama tilanne kuin esinetti-webissä
(yhteinen runko). 11/13 korjattu olemassa olevan semver-alueen sisällä (`package.json` ennallaan,
vain `package-lock.json`), ks. DECISIONS.md 2026-11-05.

**8. Jäljellä kaksi haavoittuvuutta, joiden korjaus vaatii pääversion noston — sinun päätöksesi
(sama tilanne ja sama kirjaus tehty esinetti-webin BLOCKERS.md:ään):**

- `minimatch` (moderate) `@typescript-eslint`-ketjussa: korjaus vaatisi `overrides`-pakotuksen,
  joka rikkoisi todennäköisesti lintin hiljaisesti (eri API toisaalla samassa ketjussa).
- `postcss` (high) `next`:in sisällä: korjaus vaatisi `next@16.4.5`:n, Next.js:n pääversion
  noston. Build-aikainen riski (CSS-käännös), ei ajonaikainen tuotannossa.

Next 16 -migraatio kannattaisi tehdä samalla kertaa molempiin sisarprojekteihin (yhteinen runko).
Kerro, haluatko että seuraava yöajo yrittää sitä omana isompana tehtävänä.

`PLAN.md`:n jäljellä olevat merkitsemättömät kohdat ovat ennallaan. Seuraava yöajo: tarkista,
onko jokin näistä tai kohta 8 muuttunut, ennen kuin etsit uutta tehtävää.

## Yöajo 2026-12-14: kriittinen `cross-spawn`-haavoittuvuus ja `minimatch` korjattu, vain `postcss`/Next 16 jäljellä

Ei avoimia PR:iä tätä yöajoa aloitettaessa (main ajan tasalla #22:een asti). `PLAN.md`:n kaksi
jäljellä olevaa merkitsemätöntä kohtaa (`LAUNCH_MODE=live`, aidot kuvakaappaukset) ovat edelleen
Jukan tehtäviä tai riippuvat sovelluksen olemassaolosta — ei muuttuneet.

Terveystarkistuksessa `npm audit` löysi 9 haavoittuvuutta, mukana uusi kriittinen: `cross-spawn`
7.0.0–7.1.0 (komentoinjektio Windowsissa, GHSA-ghv9-86vm-4v8m ym.) — kehitysriippuvuus. Tavallinen
`npm audit fix` (ei `--force`) korjasi sen ja kohdan 8:n `minimatch`-haavoittuvuuden (7/9 yhteensä)
olemassa olevan semver-alueen sisällä, ilman `overrides`-pakotusta jota aiempi yritys olisi
vaatinut. Ks. DECISIONS.md 2026-12-14.

Jäljellä enää yksi kohdan 8 kahdesta: `postcss` (high) `next`:in sisällä, korjaus vaatisi
`next@16.5.1`:n (pääversion nosto). Sama tilanne sisarprojektissa esinetti-web. Edelleen Jukan
päätettävissä, haluaako Next 16 -migraation omana isompana tehtävänä molempiin repoihin.

`npm run lint && npm run typecheck && npm run test` (168/168) ja `npm run build` vihreinä.
Seuraava yöajo: tarkista, onko jompikumpi PLAN.md:n kahdesta kohdasta tai postcss/Next 16
-päätös muuttunut, ennen kuin etsit uutta tehtävää.

## Yöajo 2026-12-23: kriittiset `vite`/`cross-spawn`-haavoittuvuudet korjattu, muuten ennallaan

Ei avoimia PR:iä tätä yöajoa aloitettaessa. `npm audit` löysi kaksi uutta kriittistä
dev-riippuvuuden haavoittuvuutta (`vite`, `cross-spawn` – sama sisarprojektissa esinetti-web)
ja neljä matalampaa; korjattu tavallisella `npm audit fix` olemassa olevan semver-alueen
sisällä, ks. DECISIONS.md 2026-12-23.

PLAN.md:n kaksi jäljellä olevaa merkitsemätöntä kohtaa (`LAUNCH_MODE=live`, aidot
kuvakaappaukset) ovat ennallaan – molemmat Jukan tehtäviä tai riippuvat sovelluksen
olemassaolosta. Jäljellä myös tuttu `postcss`/Next 16 -pääversiopäätös. Seuraava yöajo:
tarkista, onko jokin näistä muuttunut, ennen kuin etsit uutta tehtävää.
