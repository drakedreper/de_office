# Gjennomgang av samtykkefelt på kontaktkortet

**Status:** Faglig gjennomgang (feltkatalog og brukskartlegging)
**Tabell:** `contact` (Kontakt)
**Sist oppdatert:** 2026-08-13

## Formål

Det er behov for en gjennomgang av feltene som styrer samtykke og kommunikasjonspreferanser på kontaktkortet.

Målet er å skape oversikt over:

1. **Hvilke felt som brukes** i dag
2. **Om feltene fortsatt er relevante**
3. **Definisjon og logikk** for hvert felt (hva «Ja/Nei» faktisk betyr)
4. **Om feltet brukes i kundereiser og/eller utsendinger**
5. **Om feltet brukes av integrasjoner** — og i så fall hvilke, inkludert relaterte tabeller og poster

Uten én felles sannhet er det risiko for at samme person får e-post eller SMS via én kanal, men blir stoppet i en annen — eller motsatt: at et avslag i ett felt ikke stopper utsending i et annet system.

## Kort oppsummering

| Logisk navn | Skjemanavn | Type | Polaritet | Plattform | Brukes automatisk i utsending? | Relevans |
|---|---|---|---|---|---|---|
| Ikke tillat e-post | `donotemail` | Boolsk | **Nei-felt** (`true` = stopp) | Dynamics 365 standard | Ja: CRM-e-post, ClickDimensions, ev. CIJ | **Høy** — behold |
| Ikke tillat masse-e-post | `donotbulkemail` | Boolsk | **Nei-felt** (`true` = stopp) | Dynamics 365 standard | Ja: ClickDimensions, kampanjer, ev. CIJ kommersiell e-post | **Høy** — behold |
| Ikke SMS fra kundereise | `pp_donotsmsfromcj` | Boolsk (egendefinert) | **Nei-felt** (ut fra navn) | Egendefinert (`pp_`) | Nei, ikke plattformstandard. Kun hvis brukt i journey-betingelse, segment eller flyt | **Usikker** — verifiser |
| Tillat tekstmeldinger | `cdi_allowtextmessages` | Boolsk | **Ja-felt** (`true` = tillat) | ClickDimensions | Ja: ClickDimensions SMS. Nei: CIJ | **Høy hvis ClickDimensions SMS brukes** |
| Tillat e-post | `pp_allowemail` | Boolsk (egendefinert) | **Ja-felt** (ut fra navn) | Egendefinert (`pp_`) | Nei, ikke plattformstandard | **Usikker** — overlapp med `donotemail` |
| Tillat SMS | `pp_allowsms` | Boolsk (egendefinert) | **Ja-felt** (ut fra navn) | Egendefinert (`pp_`) | Nei, ikke plattformstandard | **Usikker** — overlapp med `cdi_allowtextmessages` og CIJ-samtykke |

**Polaritet** er viktig: standard Dynamics-felt er «ikke tillat» (opt-out), mens `cdi_`- og `pp_allow*`-feltene er «tillat» (opt-in). Å ha begge modellene synlig på samme kontaktkort uten synkronisering gir motstridende signaler.

## Systemer som leser samtykke

Kartet under viser *hvilket lag* som faktisk stopper en utsending. Felt på kontaktkortet er bare ett av flere lag.

```mermaid
flowchart TB
  subgraph kontakt [Kontaktkort - contact]
    A["donotemail"]
    B["donotbulkemail"]
    C["pp_allowemail"]
    D["cdi_allowtextmessages"]
    E["pp_allowsms"]
    F["pp_donotsmsfromcj"]
  end

  subgraph utsending [Utsendinger]
    CRM["Dynamics e-postaktivitet"]
    CDI_E["ClickDimensions e-post"]
    CDI_S["ClickDimensions SMS"]
    CIJ_E["Customer Insights - Journeys e-post"]
    CIJ_S["Customer Insights - Journeys SMS"]
  end

  subgraph relasjoner [Relaterte poster - ikke felt på kontakt]
    CPC["Contact Point Consent<br/>msdynmkt_contactpointconsent"]
    UNS["ClickDimensions Unsubscribe"]
  end

  A --> CRM
  A --> CDI_E
  B --> CDI_E
  D --> CDI_S
  CPC --> CIJ_E
  CPC --> CIJ_S
  UNS --> CDI_E
  UNS --> CDI_S
  A -.->|"kun hvis feature switch er på"| CIJ_E
  B -.->|"kun kommersiell, og kun hvis feature switch er på"| CIJ_E
  C -.->|"kun custom logikk"| CDI_E
  C -.->|"kun custom logikk"| CIJ_E
  E -.->|"kun custom logikk"| CDI_S
  E -.->|"kun custom logikk"| CIJ_S
  F -.->|"typisk journey-betingelse"| CIJ_S
```

## Feltkatalog

### 1. `donotemail` — Ikke tillat e-post

| Egenskap | Verdi |
|---|---|
| **Visningsnavn (EN)** | Do not allow Emails |
| **Visningsnavn (NO, standard)** | Ikke tillat e-post |
| **Tabell** | `contact` |
| **Datatype** | To alternativer (boolsk). `0` = Allow / Tillat. `1` = Do Not Allow / Ikke tillat |
| **Eier** | Dynamics 365 / Dataverse standard |
| **Standardverdi** | Tillat (`false`) |
| **Relevant?** | Ja |

**Definisjon og logikk**

Styrer om kontakten kan motta **direkte e-post** fra Dynamics 365, inkludert transaksjonell e-post. Når feltet er satt til *Ikke tillat*, skal plattformen ikke sende e-post til kontakten.

Dette er det strengeste e-postfeltet. Det overlapper ikke 1:1 med markedsføringssamtykke: et avslag her stopper også servicemeldinger som går via Dynamics-e-post, ikke bare nyhetsbrev.

**Kundereiser og utsendinger**

| Kanal | Respekteres automatisk? |
|---|---|
| Dynamics 365 e-postaktivitet | Ja |
| ClickDimensions e-post / Send Email-handling | Ja. Sendes ikke hvis feltet er *Ikke tillat* |
| ClickDimensions transaksjonell e-post | Ja (Click respekterer også dette feltet, i motsetning til kun `donotbulkemail`) |
| Customer Insights – Journeys (sanntid) | **Ikke som standard.** Krever at feature switch *Check contact consent in real-time journeys* er slått på. Da: transaksjonell e-post krever at `donotemail` = Tillat. Kommersiell e-post krever både `donotemail` og `donotbulkemail` = Tillat |
| Preference Center i CIJ | Oppdaterer **ikke** dette feltet |

**Integrasjoner og relasjoner**

- **ClickDimensions:** Leser feltet ved e-postutsending. Avmelding via Click setter primært `donotbulkemail`, ikke nødvendigvis dette feltet.
- **Customer Insights – Journeys:** Leser feltet kun hvis feature switch er aktiv. Primær sannhet i CIJ er *Contact Point Consent*.
- **Dataverse API / synk:** Feltet inngår i standard kontaktskjema og synkes typisk til/fra eksterne kilder som skriver Contact.
- **Relaterte poster:** Ingen egen relasjonstabell. Verdien ligger på kontaktposten.

**Anbefaling:** Behold. Dette er kjernesperre for e-post. Avklar om CIJ-feature switch er på i miljøet, slik at feltet og Contact Point Consent ikke gir ulikt resultat.

---

### 2. `donotbulkemail` — Ikke tillat masse-e-post

| Egenskap | Verdi |
|---|---|
| **Visningsnavn (EN)** | Do not allow Bulk Emails |
| **Visningsnavn (NO, standard)** | Ikke tillat masse-e-post |
| **Tabell** | `contact` |
| **Datatype** | To alternativer (boolsk). `0` = Allow / Tillat. `1` = Do Not Allow / Ikke tillat |
| **Eier** | Dynamics 365 / Dataverse standard |
| **Standardverdi** | Tillat (`false`) |
| **Relevant?** | Ja |

**Definisjon og logikk**

Styrer om kontakten kan motta **markedsførings- / masse-e-post**. Kontakten kan fortsatt ligge i markedsføringslister, men skal ekskluderes fra utsendingen.

Dette er det feltet ClickDimensions behandler som global avmelding for e-post. Transaksjonell e-post kan fortsatt gå ut hvis `donotemail` er Tillat og utsendingen er merket som transaksjonell.

**Kundereiser og utsendinger**

| Kanal | Respekteres automatisk? |
|---|---|
| Dynamics kampanjer / hurtigkampanjer | Ja |
| ClickDimensions e-postutsending | Ja. *Ikke tillat* = global unsubscribe for den konkrete kontaktposten |
| ClickDimensions transaksjonell e-post | Nei, feltet ignoreres for transaksjonelle sendinger |
| Customer Insights – Journeys | Kun hvis feature switch er på, og kun for **kommersielt** formål. Transaksjonelt formål sjekker ikke dette feltet |
| Preference Center i CIJ | Oppdaterer **ikke** dette feltet |

**Integrasjoner og relasjoner**

- **ClickDimensions:** Når mottaker avmelder seg via avmeldingslenke, settes dette feltet til *Ikke tillat* på den aktuelle Lead/Kontakt-posten. Click oppretter i tillegg en **Unsubscribe**-post. Unsubscribe gjelder e-postadressen på tvers av poster; `donotbulkemail` gjelder kun den ene kontaktposten.
- **Customer Insights – Journeys:** Valgfri ekstra sjekk, ikke primær sannhet.
- **Relaterte poster:**
  - `cdi_unsubscribe` (ClickDimensions Unsubscribe) — knyttet via e-postadresse, ev. oppslag til kontakt
  - `cdi_excludedrecipient` (Excluded Recipients) — logg over hvorfor noen ble utelatt fra en sending

**Anbefaling:** Behold så lenge ClickDimensions brukes til e-post. Dokumenter at avmelding på én kontakt ikke automatisk stopper andre poster med samme e-post — det gjør Unsubscribe-posten.

---

### 3. `pp_donotsmsfromcj` — Ikke SMS fra kundereise

| Egenskap | Verdi |
|---|---|
| **Visningsnavn** | Sannsynlig: *Ikke SMS fra kundereise* / *Do not SMS from Customer Journey* |
| **Tabell** | `contact` |
| **Datatype** | Egendefinert boolsk (`pp_`-utgiver) |
| **Eier** | Intern tilpasning, ikke Microsoft eller ClickDimensions |
| **Relevant?** | Uavklart — må verifiseres i miljøet |

**Definisjon og logikk**

Navnet tilsier et **nei-felt** som skal hindre SMS sendt fra **Customer Insights – Journeys** (kundereiser), uten nødvendigvis å stoppe SMS fra ClickDimensions, manuell SMS eller andre kanaler.

Plattformen leser ikke dette feltet av seg selv. CIJ evaluerer SMS-samtykke via **Contact Point Consent** på telefonnummeret. Dette feltet har effekt bare hvis det er brukt som:

- betingelse i en kundereise
- filter i segment / dynamisk markedsføringsliste
- sjekk i plugin, workflow eller Power Automate
- sjekk i egendefinert connector

**Kundereiser og utsendinger**

| Kanal | Respekteres automatisk? |
|---|---|
| Customer Insights – Journeys SMS | Nei (ikke standard). Mulig via custom betingelse |
| ClickDimensions SMS | Nei |
| Andre SMS-integrasjoner | Nei, med mindre de er kodet mot feltet |

**Integrasjoner og relasjoner**

Ingen kjente standardintegrasjoner. Relasjoner er kun de som er bygget internt (plugin-steg, flyt, journey). Feltet har ingen egen relasjonstabell.

**Må verifiseres**

- [ ] Finnes feltet på aktive kontaktskjemaer, eller bare i databasen?
- [ ] Brukes det i aktive CIJ-kundereiser (betingelse / gren / vent-til)?
- [ ] Brukes det i segmenter eller dynamiske lister?
- [ ] Finnes plugin / Power Automate som skriver eller leser feltet?
- [ ] Synkes verdien mot Contact Point Consent for SMS, eller lever de to lagene uavhengig?

**Anbefaling:** Hvis CIJ er kilden for SMS, bør Contact Point Consent være styrende, og dette feltet enten (a) synkes dit, eller (b) fases ut for å unngå dobbel styring. Hvis feltet bare finnes på skjemaet uten logikk bak, er det støy og bør fjernes fra skjemaet.

---

### 4. `cdi_allowtextmessages` — Tillat tekstmeldinger

| Egenskap | Verdi |
|---|---|
| **Visningsnavn (EN)** | Allow Text Messages |
| **Visningsnavn (NO, typisk)** | Tillat tekstmeldinger |
| **Tabell** | `contact` (også lead/account i ClickDimensions) |
| **Datatype** | Boolsk. `true` / Ja = tillat SMS. `false` / Nei = ikke tillat |
| **Eier** | ClickDimensions (`cdi_`) |
| **Relevant?** | Ja, dersom ClickDimensions brukes til SMS |

**Definisjon og logikk**

Dette er ClickDimensions sitt felt for **globalt SMS-samtykke** på posten. Polariteten er motsatt av Dynamics sine `donot*`-felt: her betyr *Nei* avmelding.

Når mottaker svarer med nøkkelord som `STOP`, `UNSUBSCRIBE`, `CANCEL`, `QUIT` (og flere), setter Click feltet til **Nei**. Ved Opt-In-metode opprettes i tillegg en Unsubscribe-post for telefonnummeret.

**Kundereiser og utsendinger**

| Kanal | Respekteres automatisk? |
|---|---|
| ClickDimensions SMS (bulk og enkeltmelding) | Ja. *Nei* = ikke send |
| ClickDimensions e-post | Nei |
| Customer Insights – Journeys SMS | **Nei.** CIJ leser ikke `cdi_`-felt. SMS i CIJ styres av Contact Point Consent |
| Dynamics e-post | Nei |

**Integrasjoner og relasjoner**

- **ClickDimensions SMS-leverandør** (Twilio, MessageMedia, BulkSMS m.fl.): skriver feltet ved STOP/START-svar.
- **ClickDimensions Unsubscribe** (`cdi_unsubscribe`): opprettes for telefonnummer ved Opt-In-metode.
- **ClickDimensions Excluded Recipients:** vises på SMS-sending (Opt-In) når mottaker er utelatt.
- **Ingen relasjon til CIJ Contact Point Consent** med mindre det er bygget en intern synk.

**Anbefaling:** Behold hvis ClickDimensions SMS er i bruk. Hvis SMS er flyttet til CIJ, er feltet arv og må enten synkes til Contact Point Consent eller tas av skjemaet, ellers tror saksbehandlere at «Tillat tekstmeldinger = Nei» stopper alle SMS — det gjør det ikke i Journeys.

---

### 5. `pp_allowemail` — Tillat e-post

| Egenskap | Verdi |
|---|---|
| **Visningsnavn** | Sannsynlig: *Tillat e-post* |
| **Tabell** | `contact` |
| **Datatype** | Egendefinert boolsk (`pp_`-utgiver) |
| **Eier** | Intern tilpasning |
| **Relevant?** | Uavklart — høy sannsynlighet for overlapp med `donotemail` |

**Definisjon og logikk**

Navnet tilsier et **ja-felt** (opt-in): utsending skal bare skje når feltet er sant. Det er den modellen markedsføringsloven § 15 legger opp til for elektronisk markedsføring til fysiske personer (forhåndssamtykke, med unntak for visse eksisterende kundeforhold).

Dynamics standardmodell er motsatt (`donotemail` / `donotbulkemail` = opt-out). Hvis begge vises på kontaktkortet uten at de speiler hverandre, kan en kontakt ha:

- `pp_allowemail` = Nei
- `donotemail` = Tillat

Da vil ClickDimensions og Dynamics kunne sende, mens en custom journey som sjekker `pp_allowemail` vil stoppe — eller omvendt.

**Kundereiser og utsendinger**

Ikke respektert av Microsoft eller ClickDimensions automatisk. Effekt kun via custom logikk.

**Integrasjoner og relasjoner**

Typiske steder å lete (må verifiseres):

- Power Pages / skjemaer som lagrer samtykke
- Power Automate ved opprettelse av kontakt
- Ekstern samtykkeløsning eller CDP
- Plugin som skulle speile verdien til `donotemail` / `donotbulkemail` (sjekk om speilingen faktisk kjører)

**Anbefaling:** Avklar om dette er *det juridiske samtykkefeltet* (opt-in) eller et historisk duplikat. Hvis det er juridisk sannhet, må `donotemail` / `donotbulkemail` og Contact Point Consent oppdateres fra dette feltet. Hvis det er duplikat, fjern det fra skjemaet.

---

### 6. `pp_allowsms` — Tillat SMS

| Egenskap | Verdi |
|---|---|
| **Visningsnavn** | Sannsynlig: *Tillat SMS* |
| **Tabell** | `contact` |
| **Datatype** | Egendefinert boolsk (`pp_`-utgiver) |
| **Eier** | Intern tilpasning |
| **Relevant?** | Uavklart — høy sannsynlighet for overlapp med `cdi_allowtextmessages` og CIJ SMS-samtykke |

**Definisjon og logikk**

Samme mønster som `pp_allowemail`: et **ja-felt** for SMS-samtykke. ClickDimensions bruker `cdi_allowtextmessages`. CIJ bruker Contact Point Consent på mobilnummer. `pp_donotsmsfromcj` er i tillegg et nei-felt for journeys.

Tre (muligens fire) SMS-flagg på samme kontakt er for mange. Uten synk kan alle fire ha ulik verdi.

**Kundereiser og utsendinger**

Ikke respektert automatisk av ClickDimensions eller CIJ.

**Integrasjoner og relasjoner**

Må verifiseres mot samme liste som `pp_allowemail`, pluss SMS-leverandør utenom Click/CIJ (f.eks. Vipps, dialog-API, eksterne varslingstjenester).

**Anbefaling:** Velg én eier per SMS-kanal. Speil verdien dit plattformen faktisk sjekker, og skjul resten for sluttbruker.

---

## Relaterte objekter som ikke ligger som felt på kontaktkortet

Disse må med i gjennomgangen. De påvirker utsending selv om de ikke vises i samtykkeseksjonen på kontaktkortet.

### Contact Point Consent (Customer Insights – Journeys)

| Egenskap | Verdi |
|---|---|
| **Tabell** | `msdynmkt_contactpointconsent` / `msdynmkt_contactpointconsent4` |
| **Nøkkel** | Kontaktpunkt (e-postadresse eller telefonnummer), ikke `contactid` |
| **Status** | Opted in / Opted out / Not set |
| **Styrer** | CIJ e-post og SMS (og ev. egendefinerte kanaler) |

**Relasjon til kontakt:** Ingen klassisk oppslagsrelasjon. Koblingen er at `emailaddress1` / mobilnummer på kontakten matcher kontaktpunktet. Flere kontakter med samme e-post deler derfor samme samtykke.

**Hierarki:** Compliance Profile → Purpose (kommersiell / transaksjonell / sporing) → Topic.

**Håndhevingsmodell på purpose:**

- **Restrictive:** send kun ved eksplisitt opt-in (passer markedsføringsloven § 15)
- **Non-restrictive:** send med mindre det finnes opt-out
- **Disabled:** send uten samtykkesjekk

**Viktig:** Preference Center i CIJ oppdaterer *ikke* `donotemail` / `donotbulkemail`. Hvis begge lagene er i bruk uten synk, kan kunden melde seg av i preference center og likevel ligge som «Tillat» på kontaktkortet — og omvendt.

### ClickDimensions Unsubscribe

| Egenskap | Verdi |
|---|---|
| **Tabell** | `cdi_unsubscribe` |
| **Nøkkel** | E-postadresse eller telefonnummer |
| **Styrer** | ClickDimensions e-post (alltid) og SMS (ved Opt-In-metode) |

Gjelder adressen/nummeret på tvers av Lead, Kontakt og Account. `donotbulkemail` gjelder bare den ene posten.

### Andre standardfelt på kontakt som ofte forveksles med samtykke

Disse ligger i samme «kontaktmetode»-område, men er **ikke** i den opprinnelige listen. Ta stilling til om de skal vises, skjules eller inngå i samme eierskap.

| Skjemanavn | Visningsnavn | Brukes automatisk i e-post/SMS? |
|---|---|---|
| `donotphone` | Ikke tillat telefonsamtaler | Nei for e-post/SMS. Brukes i telefonaktiviteter i kampanjer |
| `donotfax` | Ikke tillat faks | Nei |
| `donotpostalmail` | Ikke tillat post | Nei for e-post/SMS |
| `donotbulkpostalmail` | Ikke tillat massepost | Nei for e-post/SMS |
| `donotsendmm` | Send markedsføringsmateriell | **Nei.** Ingen automatisk sperre i Click eller CIJ. Kun nyttig i egne segmenter |
| `msgdpr_donottrack` | Ikke spor | CIJ sporing, kun hvis feature switch er på |
| `preferredcontactmethodcode` | Foretrukket kontaktmetode | Informativt. Stopper ikke utsending |

## Overlapp og motstrid

### E-post — tre mulige sannheter

1. `pp_allowemail` (opt-in, custom)
2. `donotemail` + `donotbulkemail` (opt-out, Dynamics/Click)
3. Contact Point Consent for e-postadressen (CIJ)

### SMS — tre til fire mulige sannheter

1. `pp_allowsms` (opt-in, custom)
2. `cdi_allowtextmessages` (ClickDimensions)
3. `pp_donotsmsfromcj` (nei-felt, sannsynlig CIJ-filter)
4. Contact Point Consent for telefonnummer (CIJ)

### Typisk feilbilde

En saksbehandler ser «Tillat SMS = Nei» på kontaktkortet og tror all SMS er stoppet. ClickDimensions respekterer `cdi_allowtextmessages`. Journeys respekterer Contact Point Consent. `pp_allowsms` gjør ingenting med mindre noen har bygget logikk.

## Anbefalt målbilde

Én eier per kanal, synlig for sluttbruker. Resten enten synkes i bakgrunnen eller fjernes fra skjemaet.

| Kanal | Anbefalt sannhet | Felt som kan beholdes som speil | Felt som bør vekk fra skjemaet hvis de ikke eier sannheten |
|---|---|---|---|
| Markeds-e-post via ClickDimensions | `donotbulkemail` + Unsubscribe | `donotemail` som hard stopp | `pp_allowemail` med mindre det er juridisk kilde |
| Transaksjonell e-post | `donotemail` og/eller CIJ transactional purpose | — | — |
| E-post via CIJ | Contact Point Consent (restrictive for kommersielt) | `donotemail`/`donotbulkemail` kun hvis feature switch er bevisst på | `pp_allowemail` |
| SMS via ClickDimensions | `cdi_allowtextmessages` (+ Unsubscribe ved Opt-In) | — | `pp_allowsms`, `pp_donotsmsfromcj` |
| SMS via CIJ | Contact Point Consent på mobilnummer | `pp_donotsmsfromcj` kun hvis det speiles til CPC | `cdi_allowtextmessages`, `pp_allowsms` |

For elektronisk markedsføring til forbrukere i Norge bør kommersielt formål i CIJ settes til **restrictive** (eksplisitt opt-in), i tråd med markedsføringsloven § 15.

## Verifikasjon i miljøet

Følgende kan ikke avgjøres fra feltnavn alene. Kjør dette før beslutning om å beholde eller fjerne felt.

### 1. Skjema og data

- [ ] Hvilke av de seks feltene ligger på **aktive** kontaktskjemaer (ikke bare i tabellen)?
- [ ] Hva er visningsnavn, standardverdi og om feltet er skrivebeskyttet?
- [ ] Fordeling: antall kontakter med Ja vs Nei per felt (avdekker om feltet faktisk brukes)
- [ ] Motstrid-spørring, for eksempel:
  - `pp_allowemail` = Nei **og** `donotemail` = Tillat
  - `pp_allowsms` = Nei **og** `cdi_allowtextmessages` = Ja
  - `cdi_allowtextmessages` = Nei **og** Contact Point Consent for SMS = Opted in

### 2. Kundereiser og utsendinger

- [ ] Er *Check contact consent in real-time journeys* slått på?
- [ ] Hvilke CIJ-formål (commercial/transactional) brukes, og er enforcement restrictive eller non-restrictive?
- [ ] Søk i alle aktive journeys etter `pp_donotsmsfromcj`, `pp_allowsms`, `pp_allowemail`
- [ ] Brukes ClickDimensions Campaign Automation, Email Send og/eller Bulk SMS i produksjon?
- [ ] Er ClickDimensions på Opt-In eller Opt-Out subscription management?

### 3. Integrasjoner

Søk i løsningen (og i kildekode/ALM) etter skjemanavnene:

| Søketerm | Hvor |
|---|---|
| `donotemail` | Plugin, workflow, Power Automate, Azure Function, SSIS/Kingsway, Dataverse-synk |
| `donotbulkemail` | Samme + ClickDimensions avmeldingsflyt |
| `cdi_allowtextmessages` | ClickDimensions, SMS-leverandør, flyt |
| `pp_allowemail` | Custom |
| `pp_allowsms` | Custom |
| `pp_donotsmsfromcj` | CIJ journeys, segmenter, custom |

For hvert treff: noter system, retning (les/skriv), og om det er produksjon.

### 4. Relasjoner å eksportere

- Contact Point Consent knyttet til e-post og mobil på utvalget av kontakter
- ClickDimensions Unsubscribe for samme adresser/nummer
- Plugin-steg og Power Automate-flyter som trigger på oppdatering av de seks feltene

## Beslutningslogg

Fylles ut når verifikasjonen er ferdig.

| Felt | Beslutning | Begrunnelse | Eier | Dato |
|---|---|---|---|---|
| `donotemail` | Behold / Skjul / Fjern | | | |
| `donotbulkemail` | Behold / Skjul / Fjern | | | |
| `pp_donotsmsfromcj` | Behold / Skjul / Fjern | | | |
| `cdi_allowtextmessages` | Behold / Skjul / Fjern | | | |
| `pp_allowemail` | Behold / Skjul / Fjern | | | |
| `pp_allowsms` | Behold / Skjul / Fjern | | | |

## Kilder

- [Dataverse contact-entitet: `donotemail`, `donotbulkemail`](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/reference/contact)
- [Customer Insights – Journeys: consent management](https://learn.microsoft.com/en-us/dynamics365/customer-insights/journeys/real-time-marketing-compliance-settings)
- [CIJ: e-post- og SMS-samtykke på kontaktpunkt](https://learn.microsoft.com/en-us/dynamics365/customer-insights/journeys/real-time-marketing-email-text-consent)
- [ClickDimensions: Unsubscribe-prosess](https://support.clickdimensions.com/hc/en-us/articles/115001162094-Click-s-Unsubscribe-Process)
- [ClickDimensions: SMS Unsubscribes / Allow Text Messages](https://support.clickdimensions.com/hc/en-us/articles/12032786074509-SMS-Unsubscribes)
- Markedsføringsloven § 15 (elektronisk markedsføring til fysiske personer)
