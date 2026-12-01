# Utviklerguide for Verdens Beste Musikkskole

Ren HTML, CSS og JavaScript. Ingen byggesteg, ingen rammeverk. Alle filer ligger i samme mappe, så alt kan lastes opp fra telefonen.

## Filene

| Fil | Hva den gjør | Endrer du ofte? |
|---|---|---|
| `stil.css` | **All** stil for hele nettsiden | Ja |
| `felles.js` | Språk, oversettelse, Farger/Svart-hvitt, knapperaden, bunnteksten | Sjelden |
| `materialer.js` | Kortene på startsiden | Ja |
| `sprak-en.js`, `sprak-pl.js` | Oversettelser fra norsk | Ja |
| `sprak-no.js` | Oversettelse til norsk for sider skrevet på engelsk (lytteguiden) | Sjelden |
| `lyd.js` | Lydmotor for spill-knappene (piano, strykere og sinustoner). Toner er MIDI-tall, og desimaltall gir toner mellom tangentene (60.14 = C pluss 14 cent) | Nesten aldri |
| `tonearter.js` | Tonearter, fortegn og tonenavn på tre språk, brukt av kvintsirkelen, skalaene og quizene deres | Sjelden |
| `skalaer.js` | Alle skalaene (trinn, tekster, sangeksempler), noter for skalaer, akkorder side om side, firstemmig sats på to notelinjer og enkeltnoter i fire nøkler, brukt av skalaleksjonen, skalaquizen, kvintsirkelen, omvendingene, harmonilæren og notelesingen | Sjelden |
| `harmoni.js` | Firstemmige akkorder for funksjoner, kadenser, kvartsekstakkorder, beliggenhet og skråstrekakkorder, brukt av harmonilæren, quizen og transponeringen | Sjelden |
| `intervall.js` | Felles regler for intervaller: navn (tall og kvalitet), bygge et intervall fra en tone, omvending og konsonans. Brukes av Intervaller, Teoriquiz: intervaller og transponering.js. Må lastes etter `tonearter.js` | Sjelden |
| `akkord.js` | Akkordanalyse: akkordene på hvert trinn i dur og harmonisk moll, akkordtype, besifring, trinnanalyse, funksjonsanalyse og stemmeføring (tett beliggenhet og firstemmig sats). Brukes av Akkordanalyse og Teoriquiz: akkordanalyse. Må lastes etter `tonearter.js`, `intervall.js` og `skalaer.js` | Sjelden |
| `forlop.js` | Akkordforløp i firstemmig sats (kontrollert stemmeføring), navnene på hvert trinn i opptaksprøvens system (Tveit: T, S, D, Tm, Ts, Ss, Đ⁷) og i parallellsystemet, omvendinger i forløp og forholdninger. Brukes av Bitreklanger og forholdninger og Quiz: akkordforløp. Må lastes etter `tonearter.js`, `skalaer.js` og `harmoni.js` | Sjelden |
| `melodi.js` | Skalatrinn i dur og harmonisk moll, en generator for tonale melodier (trinnvis, sprang i tonikatreklangen, slutt på 2–1 eller 7–1, aldri forstørret sekund) og varianter med endrede toner. Brukes av Melodilesing og melodidiktat og Gehørquiz: melodi. Må lastes etter `tonearter.js`, `intervall.js`, `skalaer.js` og `akkord.js` | Sjelden |
| `notasjon.js` | Notasjonstegn og form: tegnene tegnet som ekte notasjon (reprisetegn, volta, segno, coda, fermat, artikulasjon, dynamikk), veikart for gjentakelser og hopp, og tempo- og foredragsbetegnelsene, med navn på norsk, engelsk og polsk. Brukes av Notasjonstegn og form og teoriquizen. Må lastes etter `skalaer.js` | Sjelden |
| `transponering.js` | Intervaller med riktig stavemåte, melodiene, akkordrekkene (firstemmig sats, kontrollert stemmeføring) og de transponerende instrumentene, brukt av transponeringsleksjonen og quizen. Må lastes etter `tonearter.js`, `intervall.js`, `skalaer.js` og `harmoni.js` | Sjelden |
| `stemming.js` | Frekvenser, cent, rene intervaller, svevninger og fire temperaturer (pytagoreisk, midttone, Werckmeister III, likesvevende), brukt av leksjonen og quizen om stemming og temperatur | Sjelden |
| `rytme.js` | Rytmer, taktarter, rytmenoter på én linje, avspilling med inntelling og metronom, og trommegrooves, brukt av rytmeleksjonen og rytmequizen | Sjelden |
| `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png` | Favikonet (G-nøkkel i messing på mørk bakgrunn): SVG for nye nettlesere, 32 px PNG for eldre, og 180 px for telefonens hjemskjerm. Lenkes i `<head>` på alle sider | Aldri |
| `rytme-skarptromme.mp3`, `rytme-basstromme.mp3`, `rytme-hihat.mp3`, `rytme-treblokk.mp3` | Ekte trommeopptak fra Versilian Community Sample Library (CC0), brukt av rytmesidene. Treblokken er metronomen | Aldri |
| `Fraunces-Variable.ttf`, `Fraunces-OFL.txt`, `Lora-Variable.ttf`, `Lora-Italic-Variable.ttf`, `Lora-OFL.txt` | Skriftene til Akkordhefte, med lisensene som skal følge med. Filene må ikke endres | Aldri |
| `index.html` og innholdssidene | Bare innhold. Ingen `<style>` i sidene | Ja |

## Oppsett i hver side

```html
<html lang="no" data-side="min-side.html" data-stil="bok">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Tittel</title>
<script src="felles.js"></script>
<link rel="stylesheet" href="stil.css">
</head>
```

- `lang`: språket siden er skrevet på (`no` eller `en`).
- `data-side`: filnavnet. Brukes både av stil.css og av ordbøkene.
- `data-stil` (valgfri): `bok` gir utseendet til juksebøkene, `mork` utseendet til de mørke lyttesidene, `ovelse` utseendet til øvingssidene (gehørlekser og gehørquizene).
- `data-quiz` (valgfri): gir en øvingsside quiz-utseendet (svarknapper, noter, prøveresultat). Brukes av alle gehørquizene.
- `data-svart-hvitt` (valgfri): gir knappene Farger | Svart-hvitt.

## Oppskrifter

### Nytt kort på startsiden
Kopier en blokk i `materialer.js` og endre teksten. Legg så tittel, merke og beskrivelse inn i `sprak-en.js` og `sprak-pl.js` under `'index.html'`.

### Endre stil
Åpne `stil.css`. Den har en innholdsliste øverst, og hver side har sin egen seksjon. En regel for én side skrives slik:
```css
:where(html[data-side="intervaller.html"]) .caption { font-size: 15px; }
```
En regel for begge juksebøkene:
```css
:where(html[data-stil="bok"]) .caption { font-size: 15px; }
```
En regel uten `:where(...)` gjelder alle sider.

### Endre en tekst
1. Endre den norske teksten i siden.
2. Søk etter den gamle teksten i `sprak-en.js` og `sprak-pl.js`, og endre nøkkelen (venstre side) til den nye norske teksten. Oversett høyre side.

Glemmer du steg 2, vises teksten på norsk i alle språk. Ingenting går i stykker.

### Tekst som ikke skal oversettes
```html
<span translate="no">Verdens Beste Musikkskole</span>
```

### Tekst som bare skal vises i farger eller i svart-hvitt
```html
<span class="kun-farge">...</span>   <span class="kun-sh">...</span>
```

### Spill-knapp
```html
<button class="play-btn" data-notes="60,64,67" aria-label="Spill av C-dur">&#9658;&#xFE0E; <span>spill</span></button>
```
Tallene er MIDI-toner (60 = midtre C). Siden må ha `<script src="lyd.js"></script>` nederst i `<body>`.

### Bunnteksten
Skriv bare dette nederst i siden. Resten fylles inn av `felles.js`:
```html
<footer data-lyd="alle"></footer>
```
`data-lyd="alle"` gir kreditt for piano og strykere, `data-lyd="piano"` bare for piano, og `data-lyd=""` ingen lydkreditt. Tekst du skriver inne i `<footer>` (for eksempel en merknad) står over signaturen. Dato og tekst endres ett sted: øverst i `felles.js`, under «Innstillinger». Husk å endre de samme ordene i `sprak-en.js` og `sprak-pl.js`.

### Tekst som lages i JavaScript
```js
var T = window.VBM_T || function(s){ return s; };
el.textContent = T('Totalt: {r} av {t} riktige.', { r: 3, t: 5 });
```
Legg den norske malen inn i ordbøkene med samme `{plasser}`.

### Nytt språk
1. Legg koden til i `SPRAK` og `NAVN` øverst i `felles.js`.
2. Kopier `sprak-en.js` til `sprak-XX.js`, endre `'en'` øverst til den nye koden, og oversett høyre side.

## Testing
- `side.html?sprak=en` viser siden på engelsk uten å lagre valget. Fungerer med `no`, `en` og `pl`.
- `side.html?svart-hvitt` viser svart-hvitt-versjonen.
- Test alltid i kontrastmodus også (Windows: Innstillinger > Tilgjengelighet > Kontrastmotiver).

## Skjult for søkemotorer
Alle sider har denne linjen i `<head>`, så Google og andre søkemotorer ikke tar dem med i søkeresultatene:
```html
<meta name="robots" content="noindex, nofollow">
```
Når nettsiden er ferdig og skal bli synlig i søk, fjernes linjen fra alle sidene. Nye sider bør få den samme linjen så lenge den står på de andre.

## Før opplasting
Ta sikkerhetskopi: på GitHub, Code > Download ZIP.

## Domene og beskyttelse

Nettsiden ligger på https://verdensbestemusikkskole.no/ (GitHub Pages med eget domene).

- Filen `CNAME` i repoet forteller GitHub hvilket domene siden har. Den må ikke slettes. Den er ikke med i zip-filene, og opplasting av nye filer rører den ikke.
- `felles.js` sjekker adressen siden kjører på. På `verdensbestemusikkskole.no`, `www.verdensbestemusikkskole.no` og `mollodi.github.io` (eierens egen GitHub, også testsiden VBM-test) vises siden som vanlig. Alle andre steder viser den et banner øverst: «Originalen av denne siden finnes på Verdens Beste Musikkskole», med lenke til samme side på domenet.
- Bytter domenet igjen, endres `ORIGINAL` og `EGNE` øverst i `felles.js`.
- Alle sider har `noindex, nofollow` og signatur, og hvert verk har sin egen Verk-ID.

## Tonefarger, tonenavn og innstillinger

- Notene har tonens farge fra Newtons regnbue mens de spilles (C rød, D oransje, E gul, F grønn, G blå, A indigo, H fiolett; ♯ lysere, ♭ mørkere), de samme fargene som juksebøkene.
- Notehodene tegnet av `skalaer.js` får `data-f` (farge) og `data-navn` (tonenavn). `felles.js` farger dem når siden setter klassen `spilles`, og viser navnet i en lapp over notelinjen, øverst til høyre, bare når én tone klinger.
- Quizene (`data-quiz`) farger notene, men viser ingen navn. Sider som viser navnet selv bruker `data-uten-navn` (Notelesing).
- Tannhjulet i menylinjen åpner Innstillinger. «Svart-hvitt» (for fargeblinde og kromestesi) lagres i `localStorage` (`vbm-visning`) og gjelder hele nettstedet: notene følger sidens blekk, og tonen som spilles blir en hul note med kant.
- Alle notelinjer tegnes med den felles notekoden i `skalaer.js`. Sider med faste eksempler (juksebøkene, sangsiden, lytteguiden) lagrer bare notene som data: `<div class="vbm-notebilde" data-noter='[[b, f, oktav], ...]' data-form="melodi|akkord">`, og `skalaer.js` tegner dem. `data-fast` gir juksebøkenes faste farger (notene har alltid tonens farge, og får kraftig kant mens de spilles).
- Spill-knapper med `data-notes` farger notebildet i samme kort automatisk (`lyd.js`).
- Juksebøkene har ikke lenger egne knapper for farger og svart-hvitt. Gamle lenker med `?svart-hvitt` slår på svart-hvitt under Innstillinger.

## Lys og mørk modus

- Standard er «Automatisk»: nettstedet følger nettleseren (`@media (prefers-color-scheme: light/dark)` i `stil.css`). Lys modus bruker Akkordheftets farger, mørk modus den mørke siden med hvite kort. Juksebøkenes innholdskort beholder bøkenes eget utseende (hvitt i lys, sort i mørk).
- Under Innstillinger kan man velge Lys eller Mørk. Valget lagres i `localStorage` (`vbm-tema`) og settes som `data-tema` på `<html>`.
- Reglene for valgt tema nederst i `stil.css` er laget automatisk fra reglene for lys og mørk modus. Endrer du en farge i en av dem, lag de valgte reglene på nytt på samme måte, så de fortsatt er like.

## Ulike navn og systemer

Musikkteori er ikke standardisert. Leksjonene har derfor et eget kort, «Ulike navn og systemer» (`<section class="card ulike-kort" id="ulike-navn">`), rett før «Test deg selv». Der står det hvor bøker, land og opptaksprøven bruker ulike navn eller systemer, med kilder når det er en faglig uenighet. Nye leksjoner får det samme kortet når det finnes slike forskjeller.

Funksjonsanalyse: Harmonilære og gehørquizen om kadenser bruker parallellnavnene (Tp, Sp, Dp, t og s i moll, sP for VI i moll). Akkordanalyse og Bitreklanger og forholdninger bruker opptaksprøvens system etter Sigvald Tveit (T, S, D, Tm, Ts, Ss, store bokstaver også i moll). Begge systemene er forklart på sidene, og de andre navnene står i parentes der det trengs. Kadensens kvartsekstakkord skrives V⁶₄ (D⁶₄), slik som i opptaksprøven (`K64` i `harmoni.js`).

## Lange rekker med akkorder

Bruk `window.VBM_GRUPPER(liste, lag, holder)` (felles.js) når en rekke med mer enn fire akkorder skal på notelinjen. Den tegner alt på én linje når det får plass i full målestokk, og deler på flere linjer (høyst fire i hver) bare på smale skjermer. Kall tegningen på nytt med `window.VBM_VED_BREDDE(fn)`, som bare reagerer når bredden endres.

Tempo (Innstillinger): raskt 100, middels 65 og sakte 45 slag i minuttet; middels er standard. Resten av lyden følger samme forhold (lyd.js).

Standardinnstillinger: Svart-hvitt, Automatisk utseende, Middels tempo, piano under notene Av, nivå Alle. «Tilbakestill alle innstillinger» går tilbake til disse.

## Nivå og «Se også»

Hver oppføring i `materialer.js` har `niva` (grunnleggende, avansert eller ekspert) og `relatert` (filnavn). Startsiden viser nivået på kortet, og Innstillinger har et nivåfilter (`vbm-niva`) for startsiden og menyen. På hver side legger `felles.js` til nivået under overskriften og en «Se også»-blokk nederst, og leksjonene i Musikkteori får «Forrige leksjon» og «Neste leksjon» i rekkefølgen fra `materialer.js`. Rekkefølgen i lista er læringsrekkefølgen.

## Tonenavn og akkordsymboler

Løpende tekst bruker norske tonenavn (Ess, Fiss, Ass) med `K.tone()`. Akkordsymboler bruker ♯ og ♭ (E♭, F♯m, A♭7) med `K.akkordTone()`, men B og H beholder de norske betydningene på norsk og polsk. Engelsk bruker engelske navn i begge. Funksjonsanalysen følger opptaksprøvens system (T, S, D, Ts, Ss, Tm, store bokstaver også i moll) på alle sider; parallellnavnene står som forklaring i «Ulike navn og systemer».

## Versjonsnummer (hurtigminne)

Alle felles filer lenkes med et versjonsnummer, for eksempel `felles.js?v=58` og `stil.css?v=58`, så nettleseren henter nye utgaver etter en oppdatering. Språkfilene og `materialer.js` får samme nummer automatisk (felles.js leser det fra sin egen lenke). Når en felles fil endres: søk og erstatt `?v=58` med neste nummer i alle sider, og last opp alle sidene.

## Omvendinger

Leksjonen Omvendinger er slått sammen med Akkordanalyse (kort 5, `akkordanalyse.html#omvendinger`). `omvendinger.html` sender videre dit, så gamle lenker og bokmerker virker.

## Lagret fremgang

`felles.js` følger med på svarfeltet i alle quizene (`#ov-fb`, `.feedback`) og prøveresultatet (`#prove-poeng`) og lagrer alt i nettleseren (`vbm-fremgang`): riktige svar, beste rekke, prøver og dager det er øvd. Quizene trenger ingen egen kode. `fremgang.html` viser oversikten. Svarknappene skal alltid enten blandes eller stå i en fast rekkefølge (for eksempel «Rent» før «Svever»), aldri med riktig svar først.

## Innstillinger og lyd

Piano under notene er av som standard. «Tilbakestill alle innstillinger» sletter innstillingene og lydvalgene og laster siden på nytt. Orgel finnes på alle sider med lyd, rett etter piano. Spillknapper (▶) og lenkene i «Se også» har kantfargen #e8b866. Overtonerekken bruker `S.storStav()`, en storsats med enkelttoner (under c¹ i F-nøkkel, resten i G-nøkkel).

## Toppen og bunnen av sidene

Linjen øverst har «Alle ressurser», Meny og Innstillinger på alle sider (unntatt startsiden). Nederst setter `felles.js` inn «Se også», så forrige og neste leksjon (Musikkteori), rett over bunnteksten. Leksjonene slutter med kortet «Test deg selv». Menyen viser Min fremgang først, og gruppene flyter i kolonner.

## Søkemotorer og sitemap

Sidene har ingen «noindex»-linje. `felles.js` gir hver side hovedadressen (canonical) på verdensbestemusikkskole.no, gir søkemotorer sidens eget språk (eller språket i `?sprak=`), og skjuler alle kopier som ikke ligger på verdensbestemusikkskole.no, også VBM-test. De samme filene kan derfor lastes opp begge steder. `sitemap.xml` lister alle sider på alle tre språk; når du legger til en side, legger du til tre `<url>`-blokker (no, en, pl). Videresendingen `omvendinger.html` og `fremgang.html` står ikke i sitemap.

## Søk på startsiden

Søkefeltet filtrerer kortene på startsiden mens du skriver, i teksten slik den står på siden (også på engelsk og polsk).

## Deling og strukturerte data

Hver side har Open Graph-tagger i head (tittel, beskrivelse, adresse og delebildet `delebilde.png`, 1200 x 630), så lenker som deles, vises med bilde. Delingspakken (bilde, tittel og beskrivelse) er på engelsk for alle språk, fordi delingstjenestene ikke kjører skriptet som bytter språk. Alt annet på nettstedet er på tre språk. De må stå i HTML-en, fordi Facebook og Messenger ikke kjører JavaScript. Ny side: kopier blokken fra en annen side og bytt tittel, beskrivelse og adresse. `felles.js` legger inn strukturerte data (JSON-LD) fra materialer.js: EducationalOrganization og WebSite på startsiden, LearningResource og BreadcrumbList på de andre sidene. `404.html` vises når en adresse ikke finnes.

## Lydfilene

Alle opptak ligger på nettstedet selv: `piano-*.mp3` (Salamander Grand Piano, CC BY 3.0), `strykere-*.mp3` og `orgel-*.mp3` (VSCO 2 Community Edition, CC0) og trommelydene. Ingen lyd hentes fra andre nettsteder. Kan opptakene likevel ikke lastes, spilles enkle toner, og siden viser en kort melding med e-postadressen.

## Polsk grammatikk i maler

Når et tall eller et navn settes inn i en polsk setning, må ordet bøyes riktig (1 półton, 3 półtony, 8 półtonów; 2,4 dudnienia). Slike oversettelser skrives som funksjoner i sprak-pl.js i stedet for tekst. Unngå konstruksjoner som krever annen kasus enn nominativ for navn som settes inn (skriv for eksempel «nie występuje w tabeli» i stedet for «nie ma w tabeli»).

## Besøksteller

`felles.js` sender én melding per sidevisning til et Google Apps Script som legger en rad i eierens regneark («Visninger»), med tidspunkt, side, språk, type skjerm og hvilket nettsted besøket kom fra. Arket «Oversikt» viser summene. Adressen står i `TELLER_URL` øverst i `felles.js`; er den tom, telles ingenting. Det telles bare på verdensbestemusikkskole.no, ikke på VBM-test, og ikke roboter. Ingen informasjonskapsler, ingen lagring i nettleseren og ingen personopplysninger. Skriptet (`teller-Kode.gs`) ligger i regnearket, ikke på GitHub. Endres skriptet, må det publiseres som ny versjon av samme implementering, så adressen ikke endres.
