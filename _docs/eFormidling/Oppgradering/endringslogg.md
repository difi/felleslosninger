---
title: Endringslogg
description: ""
summary: ""
product: eFormidling
sidebar: eformidling_sidebar
redirect_from:
  - /eformidling_releasenotes
  - /eformidling_releasenotes_sentrale_komp
  - /eformidling_nm_changelog
---

## Innhold

1. [Integrasjonspunktet](#integrasjonspunktet)
2. [Sentrale komponenter](#sentrale-komponenter)
3. [KOSMOS](#kosmos)

## Integrasjonspunktet


## 4.4.1

11.12.2026

- Forbedringer
  - Utgående melding i køen der filene mangler får status FEIL med en gang (ble tidligere forsøkt sendt på nytt til difi.move.queue.maximum-retry-hours var brukt opp)
  - Utgående meldinger: audit-logg når klienten oppretter, sender eller sletter en melding
  - Forbigående feil ved sending fra køen logges som WARN uten stacktrace
  - DPE: håndter forbigående feil fra Azure Service Bus ved polling
  - Metrikker: http.client.requests tagges med URI-mal istedenfor én uri per mottaker
  - Windows med Java 25: sending av store meldinger feilet (native access er nå skrudd på i JAR-en)
  - Fjernet advarsler i loggen om tidlig opprettede bønner og serialisering av PageImpl

- Andre ting
  - Oppgradert diverse felles bibliotek

## 4.4.0

08.12.2026

- Forbedringer
  - DPO: avvis avsender uten systembruker ved opplasting
  - DPI: 404 på status for én melding stopper ikke lenger statuspolling for de andre
  - DPI: lukk ubrukte tilkoblinger og prøv GET på nytt når tilkoblingen lukkes før svar
  - DPH: lukk ubrukte tilkoblinger og prøv GET på nytt når tilkoblingen lukkes før svar
  - DPI: fjern advarsel om draft-07-skjema registrert to ganger ved oppstart
  - DPF: godta Noark 5-verdi for journalstatus og journalposttype fra SvarInn
  - DPF: lagre forsendelse-id fra SvarUt ved sending over REST

- Andre ting
  - Oppgradert diverse felles bibliotek

## 4.3.2

04.12.2026

- Forbedringer
  - DPF: DPF over REST: sending på vegne av andre går nå fra organisasjonens egen SvarUt-konto
  - DPF: DPF over REST: krever ikke lenger SOAP-brukernavnet difi.move.fiks.ut.username for egen organisasjon.
  - DPF: DPV: Altinn reject med 400, 413, 415 eller 422 får status FEIL med en gang (ikke retry i opptil 100 timer)

- Andre ting
  - Koden lett modernisert til Java 21 syntax
  - Oppgraderinger av bygg-komponent

## 4.3.1

02.12.2026

- Forbedringer
  - DPF: debug-logging av forsendelsen som sendes til SvarUt over REST
  - DPF: avvist forsendelse over SvarUt REST får status FEIL med en gang
  - DPF: debug-logging av arkivmeldingen som forsendelsen til SvarUt over REST lages
  - DPF: gyldig mottakeradresse til SvarUt over REST
 
## 4.3.0

02.12.2026

- Endret funksjonalitet
 - DPH: Ta imot meldinger via notifikasjoner fra nhn-adapter (MSH EDI REST API v3)

- Forbedringer
 - Send status MOTTATT/LEVERT først etter comit
 - Slett meldingsfiler først etter commit
 - Send statusmeldinger fra egen trådpool
 - Rydd i Spring Security-oppsettet og krev brukernavn og passord
 - Bruk varchar-parametre mot MS SQL Server

- Feilretting
 - Fiks DLQ meldinger som ikke blir slettet når receiver er tom
 - Fiks rekkefølge ab postnummer og poststed

## 4.2.5

26.11.2026
 
- Feilretting
  - Stopp feilsløyfe i kølytteren ved utsending av mange meldinger

- Andre ting
  - Hash fødselsnummer i avsenderfeltet i loggen
  - Oppgradert diverse felles bibliotek

## 4.2.4

23.11.2026

- Sikkerhetsfikset container-image ("docker image")
  - Oppdatert base-image som lukker kritisk sårbarhet CVE-2026-114938 (aka "Java4Shell")
  - Container benytter `OpenJDK Runtime Environment (build 21.0.13.1+5-LTS)`
  
- Feilretting
  - Meldinger mottatt fra SvarInn utløper ikke lenger før fagsystemet har hentet dem
  - Nedlastings-URL for SvarInn bygges fra konfigurert baseUrl
  - Bedre feilhåndtering om ServiceRegistry er midlertidig utilgjengelig
  - Logging til logstash følger konfig satt via app.logger.secureLogstash

- Andre ting
  - Oppgradert diverse felles bibliotek
  - Opprydding av properties

- Tips til sikkerhetsfiks (for dere som **ikke** benytter container-image)
  - Dersom dere er berørt av [CVE-2026-114938](https://nvd.nist.gov/vuln/detail/cve-2026-114938)
  - Oppgrader til en Java Runtime som *ikke* har sårbarheten (permanent løsning)
  - Benytt oppstarts-parameter `-XX:-UseBASE64Intrinsics` som en midlertidig løsning før det

## 4.2.3

09.11.2026
- Feilretting
  - DPI-status MOTTATT ble registrert to ganger, og LEVERT kunne forsvinne

## 4.2.2

06.11.2026

- Endringer
  - Støttetjenestene på `/manage` er strammet inn. Som standard er bare `health`, `info`, `metrics`, `prometheus`,
    `caches`, `logfile` og `loggers` tilgjengelige
  - **Berører deg som bruker KOSMOS (automatisk oppgradering):** `shutdown` er ikke lenger åpen som standard, og KOSMOS
    klarer da ikke å stoppe integrasjonspunktet ved oppgradering. Legg til `shutdown` i
    `management.endpoints.web.exposure.include` i `integrasjonspunkt-local.properties`. Se
    [Åpne shutdown-endepunktet i integrasjonspunktet](../installasjon/automatisk_oppgradering#shutdown-endepunkt)

- Feilretting
  - Oppstart feiler på MS SQL Server med over 2100 pollbare meldinger

## 4.2.1

28.10.2026

- Endringer, feilrettinger, forbedringer
  - Meldinger kunne bli stående med status OPPRETTET for alltid
  - Status-id på statuskøen som ikke finnes i DB blokkerer ikke lenger /api/statuses/peek
  - Bedre feilhåndtering ved utpakking av tom ASiC
  - Ny property som styrer hva som skjer ved feil i DPH-oppstartsjekken
  - Feil ved DPH-mottak stopper ikke lenger pollingen

- Andre ting
  - Oppgradert Spring Boot 4.1.2 og diverse felles bibliotek
  - Forbedret diverse tester

## 4.2.0

07.10.2026

- Endringer, feilrettinger, forbedringer
  - Actuator-endepunktene var ikke åpne hvis konfigurasjonen avvek fra standard
  - DPH arvet ikke keystore-oppsettet
  - IP brukte feil ServiceIdentifier
  - Arkivmelding kvittering markeres nå som statusmelding i Altinn
  - Lengden på filnavn sjekkes ved PUT for DPI

- Andre ting
  - Diverse forbedringer i bygg-kjeden internt

## 4.1.0

07.09.2026

- Ny funksjonalitet
  - Migrere SvarUt-integrasjon fra SOAP til REST i IP (støtter både SOAP og REST)

- Feilrettinger
  - DPF ekstra metadata (erstatte whitespace med underscore)
  - Slå av DPH som standard i "staging"-profilen
  - Bruk av både DPI og DPH samtidig feilet

- Genrell oppgradering
  - Oppgradering til Spring Boot 4.1 og Jackson 3.x

## 4.0.8

17.08.2026

- Opprydding
  - Fjerner DPFIO (som ikke lenger er i bruk)
  - Reduserer unødvendig "støy" i loggene

- Feilrettinger
  - INFO-brev fra digital_dpv kan igjen sendes selv om mottaker er reservert
  - Hindrer potensiell evig heng situasjon ved polling av status
  - Krever ikke lenger DPH-properties (når DPH ikke er enablet)
  - Stanser retry-loop ved client errors under sending (vil ikke kunne sendes ved neste forsøk uansett)

- Forbedringer
  - Fallback verdi for offentlig tittel og innhold for DPV / digital_dpv
  - Reduserer pollefrekvens for gamle meldinger (ned til hver time etter 30 dager som default)
  - Skrur av polling for meldinger som rapporteres som er slettet av mottaker
  - Stopper polling av meldinger som ikke lenger finnes i Altinn
  - Tar i bruk idempotency unngå duplikate correspondences ved retry på DPV
  - Legger til mulighet for å konfigurere timeouts for oauth2 tokens
  - Håndterer parsing exceptions ved nedlasting fra Altinn

- Sikkerhet
  - Diverse sikkheretsoppdateringer (3rd party bibliotek)

## 4.0.7

16.06.2026

- Fallback verdier
  - DPV: Fallback til "Tittel" i journalpost når "OffentligTittel" mangler.
  - Digital DPV: Fallback til "Ingen innhold" i digital dpv meldinger når "Innhold" mangler.
- Rettet OutOfMemoryError ved store meldinger (use-db-persistence=true)
  - Meldingsinnhold strømmes nå via midlertidige filer på disk i stedet for å holdes i minnet.
  - De midlertidige filene lagres i temp-mappen om ikke annet er konfigurert i `difi.move.nextmove.blob-cache-dir`.
  - Endringen løser også et problem for rundt Postgres, blob og transaksjoner
- DPV status fra Altinn hentes fra ny funksjon
  - Henter status om levert og lest fra "overview" funksjon i Altinn (tidligere fra details->statusHistory)
  - Endret etter forespørsel fra Altinn ("details" er en tung operasjon som kan påvirke flere systemer)
  - https://github.com/Altinn/altinn-correspondence/issues/1989

## 4.0.6

21.05.2026

- Inneholder bugfikser
  - Rett rekkefølgen på DPI kvitteringer 
  - Feil på innkommende DPF vil ikke blokkere nedlasting av resten
- Forbedringer og justeringer
  - Maks størrelse for DPI justert til 50MB (ihht spesifikasjon)
  - Rydder bort logging som gikk direkte til console (bruker nå standard logging)
  - Oppdatert konfugurasjon for logging (fjerner varsler under oppstart)
- Ny funksjonalitet
  - Mulighet for å opprette flere "på-vegne-av" DPO systembrukere via web-ui

## 4.0.5

13.05.2026

- Setter Orbyt som ny leverandør av DPI i produksjon
- Fikser nullpointer om sikkerhetsnivå mangler i SBD (MOVE-5021)
- Se utfyllende informasjon her : [https://status.digdir.no/incidents/sn79sj63xv7w](https://status.digdir.no/incidents/sn79sj63xv7w)

## 4.0.4

29.04.2026

- Sjekk som utføres ved oppstart for å bekrefte at de konfigurerte på-vegne-av-organisasjonene har tilgang og kontakt med Altinn – Gjelder for DPO.
- Mappe flere verdier til Altinn for DPV

## 4.0.3

17.04.2026

- Inneholder bugfikser etter 4.0.2
- Inneholder sikkerhetsoppdateringer etter 4.0.2
- Inneholder forbedringer etter 4.0.2
  - Aksepterer trailing slash i URL’er (men det anbefales ikke)
  - Logger valideringsfeil fra Altinn med “rå JSON” (forslag fra Dag Sommer)
  - Maskerer sensitive properties fra visning i GUI

## 4.0.2

10.04.2026

- Sorterer meldingene som hentes ned fra Altinn for å få riktig rekkefølge på statuser
- Tar i bruk nye maskinporten scopes for eformidling
- Orbyt URL som default DPI leverandør i TEST (Tieto URL fremdles default for PROD)
- Setter sekvensgenerering i database til "legacy" modus (bakover kompabibelt med IP v2)
- Tatt inn PR fra Runar Kristoffersen i RKMEDIA (mulig å tidsavgrense conversation søk)
- Løser et par problem for PostgreSQL database (MOVE-4932)
- Teknisk konfig endring (default TRANSACTION_READ_COMMITTED for å unngå samtidighets problem kø/base)
- Normale sikkerhetsoppgraderinger av 3rd party bibliotek

## 4.0.1

25.02.2026

**Forbedringer**
- Sikker logging med inkludert sertifikat som standard
- Oppdaterte produksjons url'er for Altinn v3 som standard (DPO og DPV)
- Normale sikkerhetsoppgraderinger av 3rd party bibliotek

## 4.0.0

04.02.2026

**Ny funksjonalitet**
- Migrert til Altinn 3 for Altinn Formidling (DPO) og Altinn Digital Post (DPV)

## 3.0.2

14.01.2026

**Feilretting**
- IP taklar no ukjente ServiceIdentifiers fra SR

## 3.0.1

11.12.2025

**Feilretting**
- IP kan feile ved bruk av ekstern database

## 3.0.0

17.09.2025

**Varsla endringar og oppgraderingar**
- Sjå [Samarbeidsportalen](https://samarbeid.digdir.no/eformidling/viktige-endringar-i-integrasjonspunktet-til-eformidling-eit-stort-sikkerhetsloft/3218)

## 2.28.5

24.04.2025

**Ny funksjonalitet**

- Støtte for lesing av base-64-koda sertifikatfiler

## 2.28.4

08.04.2025

**Feilretting**

- Nye standard-verdiar for URL-ar mot interne tenester

## 2.28.3

27.03.2025

**Feilretting**

- Støtte for standard java proxy server konfigurasjon

## 2.28.2

19.03.2025

**Vedlikehald**

- Patch av kritisk sårbarheit i Tomcat sjå: https://tomcat.apache.org/security-9.html#Fixed_in_Apache_Tomcat_9.0.99

## 2.28.1

09.10.2024

**Feilretting**

- Ikkje mogleg å senda utskriftsmelding utan land-informasjon

## 2.28.0

27.09.2024

**Feilretting**

- For streng validering innført mot Skatteetaten si utskriftsteneste 

## 2.27.0

09.09.2024

**Vedlikehald**

- Støtte for nye Commfides-policyar

## 2.26.0

22.08.2024

**Vedlikehald**

- Tilpassingar i meldingsformatet for sending til Skatteetaten si utskriftsteneste 

**Feilretting**

- Nullverdiar i SvarInn-metadata fører til nullPointerException 

## 2.25.0

08.02.2024

**Ny funksjonalitet**

- Lagt til adressevalidering for DPI sending uten fødselsnummer (kan ikkje vera tom)

**Vedlikehald**

- Oppdatering av diverse rammeverk


## 2.24.1

10.11.2023

**Feilrettingar**

- Fiksar ein feil på grensesnittet som vart introdusert i versjon 2.24.0

## 2.24.0

02.11.2023

**Funksjonalitet**

- Ny funksjonalitet for uthenting av statusar mellom to tidspunkt. ([**Api-dokumentasjon**](https://docs.digdir.no/docs/eFormidling/Utvikling/integrasjonspunkt_eformidling2_api_restdocs#_example_5_time_range_5))

**Vedlikehald**

- Patchar av ulike rammeverk. Bl.a er ActiveMQ bumpet til versjon 5.16.7 og den medfølgende H2 databasen til versjon 2.2.224 for å unngå mulig sårbarheit i eldre versjonar.
- **NB!** Dette krever at ein fjerner ActiveMQ-mappa og begge databasefilene (.db) fra integrasjonspunktmappa. Dersom ein vil unngå tap av historikk må den eksisterende H2-databasen migreres før oppgradering. Sjå korleis her: https://h2database.com/html/tutorial.html#upgrade_backup_restore

## 2.23.1

11.10.2023

**Vedlikehald**

- Helsesjekken i Docker-biletet til Integrasjonspunktet brukar no Wget i staden for cURL

## 2.23.0

22.09.2023

**Funksjonalitet**

- Støtte i DPI-klienten for fleire nye policyar i verksemdssertifkat frå Commfides

## 2.22.1

19.09.2023

**Funksjonalitet**

- Støtte i DPI-klienten for ny policy i verksemdssertifikat frå Commfides

## 2.22.0

19.09.2023

**Funksjonalitet**

- Ny DPI-infrastruktur innført som standard-innstilling i eFormidling

**Feilrettingar**

- Korrelasjons-ID vert kun tilordna på relevante logginnslag
- Meir forståelege feilmeldingar ved feilresponar frå FIKS/SvarUt

## 2.21.0

29.08.2023

**Funksjonalitet**

- Innføring av ny URL og IP-adresse hjå Kontakt- og Reservasjonsregisteret ([krever brannmuråpning hos DPI-avsendarar som sender til utskrifttenesta](https://status.digdir.no/incidents/7x95zny40r8c))
- Utskriving av sky-konfigurasjon

**Feilrettingar**

- Vedlegg på avtalt-meldingar vert mottekne

## 2.20.0

28.06.2023

**Feilrettingar**

- Integrasjonspunktet slår ikkje opp json-schema.org og annet ved oppstart
- Mottakers løsning krasjer ikkje dersom for store filer blir sendt til mottaker som har har BEST/EDU
- Hovuddokumentet kjem først i lista over vedlegg ved mottak av SvarInn-meldingar

## 2.19.0

06.06.2023

**Feilrettingar**

- setTidspunkt i SvarInnconverter returnerer no data på rett format.

## 2.18.0

23.05.2023

**Funksjonalitet**

- Lagt til støtte for SEID 2.0-test-verksemdssertifikat i test og QA

## 2.17.1

11.05.2023

**Funksjonalitet**

- Støtte for Seid 2.0-sertifikat i DPI-klienten til Integrasjonpunktet

## 2.17.0

09.05.2023

**Funksjonalitet**

- Innføring av utskriftsteneste frå Skatteetaten som standard-val i eFormidling

## 2.16.2

05.05.2023

**Feilrettingar**

- Ved sending av DPI blir det registrert dobbel MOTTATT når MOTTATT kjem etter LEVERT: Proxy-klienten vil ikkje motta MOTTATT-statusar, kun LEVERT.

---

## 2.16.1

03.05.2023

**Feilrettingar**

- Dobbel mottatt vert ikkje registrert ved sending av digital post til innbyggarar.

---

## 2.16.0

25.04.2023

**Funksjonalitet**

- Overgang til nytt Maskinporten-test-miljø i eFormidling sitt staging-/QA-miljø
- Støtte for test-verksemdssertifikat SEIDv2 frå Buypass og Commfides

**Vedlikehald**

- Oppgradering av avhengigheitar i Docker-biletet

---

## 2.15.0

31.03.2023

**Funksjonalitet**

- Muligheit for å sette egen levetid per meldingstype: https://docs.digdir.no/docs/eFormidling/installasjon/installasjon#levetid-for-meldinger

**Feilrettinger**

- Hindre at status MOTTATT kommer etter LEVERT for DPI meldinger
- Ved bruk av proxyklient for DPI fortsetter ikke polling av meldingsstatus etter at melding er levert
- DPI kvitteringer følger nå konfigurert intervall
- Arkivmelding-kvittering med receiptType ERROR får ikke lenger status LEST
- Integrasjonspunktet slår opp på json-schema.org (og sikkert andre ved behov) ved oppstart
- Sletting av tempfiler utføres nå som forventet

---

## 2.14.0

07.02.2023

- Retta autentiseringsfeil som oppstod ved mottak av meldingar fra KS SvarInn ved bruk av mottakersystem med fleire organisasjonsnummer

## 2.13.0

06.02.2023

- Retta ein ny og sjelden feilsituasjon for DPI-meldingar som førte til at integrasjonspunktet kom i ein tilstand der ein ikkje fekk henta inn kvitteringar
- Retta problem med at sletting av filer feila ved mottak med BEST/EDU

## 2.12.0

09.12.2022

- Ugyldig korrespondanseparttype skal bli ignorert ved sending av DPF-meldingar
- Klikk på messageID vil no åpne statusen til gitt melding i ny fane i grensesnittet.
- Tilrettelegging for ny DPI-utskriftsteneste

## 2.11.0

07.11.2022

- Tilgjengeliggjere rawReceipt for meldingsstatuser på DPIs gamle XML-format også ved FEIL fra H2
- Sjelden feilsituasjon i DPI fører til at integrasjonspunktet kjem i ei tilstand der ein ikkje klarer å hente inn kvitteringar
- Feil ved pop av melding ved bruk av Postgres
- Opplasting av arkivmelding.xml til integrasjonspunktet feiler ved bruk av MySQL
- Sporadisk NullPointerException ved innhenting av status for sendt melding fra KS SvarUt
- Setja spring.datasource.hikari.autoCommit=false som standard
- Skille mellom arkivmelding og arkivmelding_kvittering i brukargrensesnittet for integrasjonspunktet
- Oppdatere Azure Service Bus biblioteket
- På vegne av DPF:

  NB! Dersom du har underorgnr registret på mottakersystemet ditt må dei leggast inn slik i propertiesfila (samme username/password som allerede er i bruk):

  difi.move.fiks.inn.paa-vegne-av.orgnr-til-undervirksomhet.username=username

  difi.move.fiks.inn.paa-vegne-av.orgnr-til-undervirksomhet.password=password

- IOException frå blob-parsing vert fanga i NextMoveMessageInService
- Feil DPI property i prod mot hj2
- efm-mocks oppdatert iht nyeste integrasjonspunkt
- Innhenting av meldingsstatuser stopper ikke opp ved meir enn 2100 uteståande meldingsstatuser ved bruk av MSSQL
- IP-pop av avtaltmelding uten ASIC gir ikkje feil lenger
- Skru av OSIV i integrasjonspunktet

## 2.8.4

25.10.2022

- Oppgradert Apache Commons Text til versjon 1.10.0

## 2.8.3

08.09.2022

- Fikset feil der integrasjonspunktet i enkelte tilfeller produserte ugyldige arkivmeldinger ved mottak fra KS SvarInn: manglende systemId, manglende journaldato og journaldato fra før kristus
- Lagt til støtte for å ekskludere alle filer bortsett fra PDF fra print ved bruk av KS SvarUt

## 2.8.2

01.07.2022

**Funksjonalitet**

- Lagt til indeks i databasetabell (conv_id indeks i message_status). Reduserer behovet for iterasjon igjennom tabeller og aukar fart på oppslag i database.

**Feilrettinger**

- Rettet feil ved duplikate innslag i databasetabell. (next_move_message_entry)

---

## 2.8.1

30.05.2022

**Feilrettinger**

- Manglande transaksjon på status-grensesnittet.

---

## 2.8.0

24.05.2022

**Funksjonalitet**

- Lagt til støtte for DPI-kvitteringer på gammelt format for å støtte proxy klient funksjonalitet.

**Feilrettinger**

- Lagt til manglande felt i arkivmelding etter mapping frå SvarInn.
- Manglande transaksjon ved håndtering av kvitteringer for DPI.

---

## 2.7.0

10.05.2022

**Funksjonalitet**

- Utvida kapabilitietsoppslaget til å også innholde informasjon om innbyggers postkasseleverandør.
- Støtte for eDialog via svarInn med fallback avsender ved manglende organisasjonsnummer på avsender.

**Feilrettinger**

- Rettet feil i conversations-APIet som kunne oppstå ved bruk av PostgreSQL.

---

## 2.6.2

11.04.2022

**Feilrettinger**

- Fjernet bug der Arkivmelding_kvittering blir generert for DPF og DPV selv om BestEdu er i bruk.

---

## 2.6.0

07.04.2022

**Funksjonalitet**

- Side for meldingsoversikt viser nå kolonner for "MessageId" og "ConversationId", istedenfor berre "ID".

**Feilrettinger**

- Feilretting for manglende statuser i status kø-API.
- Retting av feil relatert til DPI for conversations-API

---

## 2.5.1

05.04.2022

**Feilrettinger**

- Fjerna validering på senderRef som UUID for å støtte bakoverkompatibilitet med BEST/EDU (eFormidling 1)

---

## 2.5.0

04.04.2022

**Funksjonalitet**

- Generert arkivmeldingkvittering legges på kø for forsendelser som går mot DPV og DPF.
- Fjerna bruk av Optionals på påkrevde felt i SBD.
- Arkivmeldingkvittering handtering for andre kanalar enn DPO

**Feilrettinger**

- Lagt inn manglande felt `messageId, system og tidspunkt` i arkivmelding.xml ved forsendelse frå best/edu (eFormidling 1).

---

## 2.4.1

01.04.2022

**Feilrettinger**

- Retta feil der rekkefølge på innholdet i StandardBusinessDocument hadde ei påkrevd rekkefølge, dette var eit brudd med API-et og påverka nokre implementasjonar av REST-APIet ved sending.

---

## 2.4.0

25.03.2022

**Funksjonalitet**

- Støtte for På-vegne-av funksjonalitet for DPO
- Støtte for DPI på ny infrastruktur. Her kan en velge gammal eller ny infrastruktur vha properties. Gammal infrastruktur er aktivert som standard. Den nye infrastrukturen ikkje er klar per 25.03.22.
- Støtte for å lese kvitteringer frå gammal og ny DPI-infrastruktur i parallell.
- Støtte for å konfigurere kønamn i activemq for å ha 2 integrasjonspunkt som brukar samme activemq.
- Standardisert/Forenklet avsenderadresse for meldinger sendt på-vegne-av
- Støtte for å sende post til personer utan å oppgi fødselsnummer
- Flyttet BusinessCertificateValidator ut i efm-commons biblioteket for å tilrettelegge for gjenbruk.
- Støtte for å ekskludere hvilke filer som skal ekskluderes fra print ved bruk av KS SvarUt.

**Feilrettinger**

- fiksa feil ved oppretting av manifest for DPI

---

## 2.3.2

27.01.2022

**Funksjonalitet/feilretting**

- Bugfix 2.3.1

---

## 2.3.1

26.01.2022

**Funksjonalitet/feilretting**

- støtte for å spesifisere forsendelsestype for KS SvarUt på meldingsnivå

---

## 2.3.0

17.01.2022

**Funksjonalitet/feilretting**

- støtte for å legge fagsystem og versjon som er i bruk i eFormidling i user-agent header
- Retta feil der Statuser for Avtalt-meldinger blir ikke sendt
- Retta feil der Hikari konsumerte alle tilgjengelige connections til database
- Missing default value for property difi.ssl.key-store-type
- Logge utvalgte properties under oppstart i IP
- Støtte for å sende meldinger over DPO for samme organisasjon fra fleire integrasjonspunkt
- Justere sending av taushetsbelagt/sensistiv post til Altinn
- Ryddet i xml/ws-biblioteker
- Legg inn document_identifier i status logginga
- Hindre integrasjonspunktet i å starte opp dersom kontakt med Eureka ikkje oppnås
- Flyttet konfigurasjon fra Eureka til integrasjonspunktet
- Oppgradert integrasjonspunktet til Spring boot 2.6.2
- Håndtering av meldinger uten vedlegg eller asic ved at /api/messages/in/pop/<id> returnerer 204.

### 2.2.6

08.10.2021

**Feilrettinger**

- Håndtere nytt kommende felt "ekstraMetadata" i SvarInn responsen (DPF) for å unngå JSON unmarshalling error.

---

### 2.2.5

01.10.21

**Features**

- Støtte for difi.\* prefix for ofte benytta spring/javax/server-properties. Desse [finn du her](../installasjon/installasjon#konfigurer-integrasjonspunktet)

**Feilrettinger**

- Visning av kvittering LEVERT dukker nå opp i statusnettsiden på /conversations.
- rettet optistimistisk låsefeil ved handtering av flere forespørsler mot tom database.
- Fikset trådsikkerhet i RestTemplate benyttet til uthenting av token frå Maskinporten.
- PostgreSQL - rettet transaksjonsfeil som førte til problem med uthenting av store objekter.
- Tilkoblinger til DPV har nå begrenset levetid.

---

### 2.2.4

20.08.21

### Hva er endret/nytt?

- Fikset: Peek i eFormidling 2 tar ikke hensyn til mer enn en query parameter"

---

### 2.2.3

28.06.21

### Hva er endret/nytt?

**Features**

- Rettet utilsiktet endring som førte til krav om gyldig UUID for senderRef for best/edu grensesnittet.
- Utvidet forretningsmelding med støtte for eInnsyn-kvittering.
- Rettet en feil ved låsing mot database ved bruk av flere einnsyn-klient konsumenter mot integrasjonspunktet.
- Lagt til mulighet for å konfigurere om en vil sette frist ved sending av post til Altinn postboks.
- Added curl to Docker image.

---

## 2.2.2

14.06.2021

### Hva er endret/nytt?

**Features**

I denne versjonen er det gjort flere endringer for å bedre paralellitet ved sending og lesing fra kø vha konfigurerbare verdier for antall tråder og kanaler. Det er også innført en ytelsestest-profil og målinger for svartider på forespørsler.

- Innført valgfri prosess-parameter for capabilities oppslag.
- Måling av svartider for utgående forespørsler.
- Innført ytelsestest-profil(YT)
- Støtte for å deaktivere cache i YT-profil
- Forbedret throughput på uthenting av kvitteringer for DPI.
- Mulighet for å konfigurere hvor mange tråder som skal brukes til sending. Standard er 10.
- Konfigurerbar property for å ikke slå opp i DSF ved sending til DPI.
- Konfigurerbar tråd pool for Sikker Digital Post klient i integrasjonspunktet.
- Konfigurerbart hvor regelmessig meldingsstatuser skal hentes i DPV og DPF.
- Innført paging for å redusere minnebruke ved oppslag av meldingsstatuser i DPV og DPF.

_Alle nye properties finner du [her](../installasjon/forberede_installasjon#brannmuråpninger)_

---

## 2.2.1

05.05.2021

### Hva er endret/nytt?

**Features**

Denne versjonen markerer overgangen fra OIDC-provider til Maskinporten, da det er en forutsetning for bl.a. bruk av på-vegne-av funksjonalitet (delegering) for DPO. I tillegg inneholder den flere mindre feilrettinger og endringer:

- Ved bruk av DPF, kan SvarInn nå skrus av separat via property “difi.move.fiks.inn.enable”. Denne har standardverdi tilsvarende “difi.move.feature.enableDPF“.
- På-vegne-av DPV hadde feil avsender i varseltekst. Denne settes nå til organisasjonen som blir sendt på vegne av.
- Egendefinert DPV varslingstekst støtter nå substitusjonsvariabelen “$reporterName$“ (i tillegg til allerede eksisterende “$reporteeName$“) .
- Ifm. overgangen til Maskinporten, benyttes nå en nyere versjon av DSF som støtter flere adresselinjer. Integrasjonspunktet vil automatisk tilordne adresselinjene til feltene i forretningsmeldingen “urn:no:difi:digitalpost:xsd:fysisk::print“, men det er ikke gjort endringer i grensesnittet til kapabilitetsoppslag. Her vil adresselinjene ligge separert med semikolon (;) i “street”-feltet.
- For å støtte en enklere overgangsfase for sakarkiv-leverandører ved implementasjon av eFormidling 2.0-grensesnittet, har vi fjernet kravet om UUID i ReceiverRef i SBDH. Denne valideringen vil bli gjeninnført ved et senere tidspunkt.
- [OBS. For å ta i bruk versjonen må en ha ny brannmuråpning](../installasjon/forberede_installasjon#brannmuråpninger-i-produksjon) 146.192.252.50:443 - maskinporten.no (TCP)

---

## 2.2.0

09.02.2021

### Hva er endret/nytt?

**Features**

- Tilrettelegging for at integrasjonspunktet skal kunne brukes i fire-hjørners modell, ved å introdusere støtte for plugins. Eksempelprosjekt: https://github.com/felleslosninger/efm-ip-plugin-example - Connect to preview

- Støtte for FIKS IO

- Validering av eget sertifikat, samt. sertifikat registrert i Virksert, både ved oppstart og sending av melding

- Ny raskere pollingoperasjon mot Altinn

- Asynkron sletteoperasjon i API for innkommende meldinger - mindre sårbar for nettverksfeil

- Innført støtte for JSON appender til stdout. Settes via property app.logger.stdoutAppender=JSON (default CONSOLE)

- Støtte for RFC5987 i name-attributt for filopplasting til utgående meldinger

- Nytt endepunkt for sletting av meldinger i status-API

- Introdusert logging av correlationId for meldingsflyt (og feil-logging)

**Feilrettinger:**

- Oppslag mot KRR hvor mottakere mangler enten mobil eller epost vil ikke føre til feil under forsendelse, så lenge én av verdiene er satt (kun ett av mottakene for varsling er påkrevd)

- Rettet prefetching-feil i forsendelseskø (ActiveMQ), som kunne føre til at feilende forsendelser blokkerte køen

- Filtrering av innkommende meldinger fungerte ikke som forventet (API)

- Error-respons uten melding fra noark-klient førte til feilsituasjon

- Manglende timeout-config for serviceregistry-klient

Fjernet logging-spam fra servicebus AMQP-klient under shutdown

Full endringslogg: [Release notes for 2.2.0](https://difino.atlassian.net/secure/ReleaseNote.jspa?projectId=10000&version=10196)

---

## 2.1.3

18.08.2020

### Hva er endret/nytt?

- Validering av felt ved sending av DPF-forsendelser\*\*

**Mindre feilrettinger:**

- Content-Disposition name-field does not support RFC5987

Full endringslogg: [Release notes for 2.1.3](https://difino.atlassian.net/secure/ReleaseNote.jspa?projectId=10000&version=10191)

---

## 2.1.2

01.07.2020

### Hva er endret/nytt?

- Basic auth for alle endepunkter integrasjonspunktet tilbyre (bortsett fra "manage/health"\*\*

- Går over til bruk av JWK(JSON Web Key) for signering i integrasjonspunkt - hentes fra et nytt endepunkt i SR.\*\*

**Mindre feilrettinger:**

- Content-disposition name-felt støtter ikkje support RFC5987

- "0MB" vises som feilmelding når size limit er mindre enn ein megabyte.

Full endringslogg: [Release notes for 2.1.2](https://difino.atlassian.net/secure/ReleaseNote.jspa?projectId=10000&version=10187)

---

## 2.1.0

05.03.2020

### Hva er endret/nytt?

**Ny meldingstype - Avtalt:**

**Batchoppdatering av DPV/DPF statuser:**  
Istedenfor å sjekke status for en og en melding blir dette gjort som en batchjobb. Øker ytelsen.

**Grafisk statusgrensesnitt:**  
Etter ønske er det nå lagt til avsender orgnr, samt søkbar messageReference. Forenkler oversikten i status GUI.

**Mindre bugfixes:**

- Spamvarsling av DPV meldinger er fikset
- KS avviser duplikate forsendelser med en gang.

Full endringslogg: [Release notes for 2.1.0](https://difino.atlassian.net/secure/ReleaseNote.jspa?projectId=10000&version=10174)

---

## 2.0.10

16.12.19

[Release notes for 2.0.10](https://difino.atlassian.net/secure/ReleaseNote.jspa?projectId=10000&version=10173)

---

## 2.0.9

12.12.19

[Release notes for 2.0.9](https://difino.atlassian.net/secure/ReleaseNote.jspa?projectId=10000&version=10172)

---

## 2.0.8

09.12.19

[Release notes for 2.0.8](https://difino.atlassian.net/secure/ReleaseNote.jspa?projectId=10000&version=10170)

---

## 2.0.7

18.11.19

[Release notes for 2.0.7](https://difino.atlassian.net/secure/ReleaseNote.jspa?projectId=10000&version=10169)

---

## 2.0.6

01.11.19

[Release notes for 2.0.6](https://difino.atlassian.net/secure/ReleaseNote.jspa?projectId=10000&version=10168)

---

## 2.0.5

16.10.19

[Release notes for 2.0.5](https://difino.atlassian.net/secure/ReleaseNote.jspa?projectId=10000&version=10166)

---

## 2.0.4

07.10.19

[Release notes for 2.0.4](https://difino.atlassian.net/secure/ReleaseNote.jspa?projectId=10000&version=10165)

---

## 2.0.3

01.10.19

[Release notes for 2.0.3](https://difino.atlassian.net/secure/ReleaseNote.jspa?projectId=10000&version=10163)

---

## 2.0.2

25.09.19

[Release notes for 2.0.2](https://difino.atlassian.net/secure/ReleaseNote.jspa?projectId=10000&version=10161)

---

## 2.0.1

[Release notes for 2.0.1](https://difino.atlassian.net/secure/ReleaseNote.jspa?projectId=10000&version=10162)

---

## 2.0.0

20.09.19

- eFormidling 2.0 API
- mm.

---

### 1.7.94

25.01.19

```
MOVE-1125 - Dersom en DPO-melding havner i dlq'en til mottaker, sender mottaker en appreceipt tilbake (dette for å si i fra hvis meldingen stopper opp på vei til sakark f.eks)
MOVE-1246 - Endring av IP-adresser iDigitaliseringsdirektoratets  driftmiljø. Opdaterte logstash URL for staging og produksjon profilene (miljøene)

Det vil si:
- Dersom en DPO-melding havner i dlq'en til mottaker, sender mottaker en appreceipt tilbake (dette for å si i fra hvis meldingen stopper opp på vei til sakark f.eks)
- dersom avsender ikke får leveringskvittering/kvittering som avslutter "polling" innen den tid timeout er satt (24t), får meldingen feilstatus i statusgrensesnittet.
```

---

## 1.7.93

12.10.2018

```
MOVE-956 setter connect- og sockettimeout i restklienten mot servicebus. For å unngå kø på servicebus.
```

---

## 1.7.92

24.09.2018

Dette er endringer fra v1.7.90 t.o.m v.1.7.92. Ingen prod-release på 90 og 91.

```
MOVE-852 endring av databasemodell for å støtte MySQL
MOVE-839 Defaultverdier for jpInnhold, orgnr i SvarInn-melding. Mulighet for å angi "fiktiv" organisasjon dersom
det mangler; settes via. property: difi.move.fiks.inn.fallbackSenderOrgNr=123...
MOVE-859 SvarSendesTil-felt i SvarUt-melding er nå alltid basert på InfoRecord til mottaker (tidligere hentet fra
 Avsmot)
MOVE-860 Retting av IndexOutOfBounds-feil ifm. polling av kvitteringer mot FIKS
MOVE-858 Manglende xml-tag i AppReceipt fra p360
MOVE-870 Oppgradering av azure-servicebus bibliotek (brukes ifm. batch-lesing av eInnsynsmeldinger)
MOVE-869 Fjernet namespace prefix i AppReceipt xml siden WebSak sliter med å lese disse
MOVE-874 Sikkerhetsnivå for DPF-meldinger blir nå satt basert på oppslaget fra Service registry mot SvarUt. Dersom mottaker har både nivå 3 og 4 velges sistnevnte
```

---

## 1.7.89

21.08.2018

```
MOVE-794 - AppReceipts på egen kø
MOVE-724 - fjernet personnr som ble logget dersom det oppstod feil
MOVE-796 - Fiks for polling ved exceptions
MOVE-725 - servicebus host flyttet til properties
MOVE-328 - dumping av payload til disk når den når DLQ
MOVE-817 - UUID-validering av sender- og receiver.ref i envelope
MOVE-836 - fiks av kritisk bug som har eksistert siden 1.7.87
MOVE-837 - feil i mapping av svarSendesTil mot FIKS
```

---

## Sentrale komponenter

## ServiceRegistry 2.18.1

28.11.2023

**Feilretting**

- Fiksar glipp i logg-oppsettet til applikasjonen

## ServiceRegistry 2.18.0

17.11.2023

**Funksjonalitet**

- Oppgraderingar av ymse avhengigheiter i applikasjonen

## ServiceRegistry 2.17.0

22.09.2023

**Funksjonalitet**

- Støtte for fleire nye policyar i verksemdssertifkat frå Commfides

## ServiceRegistry 2.16.0

19.09.2023

**Funksjonalitet**

- Støtte i DPI-klienten for ny policy i verksemdssertifikat frå Commfides

## ServiceRegistry 2.15.0

31.08.2023

**Feilrettingar**

- Ustabilitet i sending av digital post til innbyggar fom. 30.08.2023 grunna endra respons frå andre interne tenester

## ServiceRegistry 2.12.0

09.05.2023

**Endringar**

- Innføring av utskriftsteneste frå Skatteetaten som standard-val i eFormidling

## ServiceRegistry 2.10.0

27.03.2023

**Endringar**

- MOVE-2851 Ny implementasjon mot moderne folkeregister

## ServiceRegistry 2.9.0

**Endringar**

- MOVE-3059 La tausheitsbelagte meldingar verta sende til FIKS

## ServiceRegistry 2.8.0

**Endringar**

- MOVE-3067 Oppgradering av efm-common (delt bibliotek i portefølja)

## ServiceRegistry 2.7.0

22.11.2022

**Endringer**

- MOVE-2946 Retting av av service registry tolker TCP timeout mot ELMA som "participant not found"
- MOVE-3003 Oppgradere peppol-biblioteker i SR

## ServiceRegistry 2.6.1

03.11.2022

**Endringer**

- MOVE-2993 Integrasjonspunkt startar ikkje opp med Seid 2.0-sertifikat

## ServiceRegistry 2.6.0

12.10.2022

**Endringer**

- MOVE-2916 Taushetsbelagte meldinger må ikkje sendes til FIKS
- MOVE-2914 Legge inn retry mot KRR/MF

## ServiceRegistry 2.5.0

22.03.2022

**Endringer**

- MOVE-2783 Bruk av OSIV kan potensielt gi ytelesproblem. Skrudde av OSIV og fikset lasting av documenttype fra process.

## ServiceRegistry 2.4.0

28.02.2022

**Endringer**

- MOVE-2728 Utvide mock for virksomheter med statisk returadresse
- MOVE-2742 Feilretting logging

## ServiceRegistry 2.3.0

17.02.2022

**Endringer**

- MOVE-1992 Støtte for på-vegne-av DPO

## ServiceRegistry 2.2.0

11.01.2022

**Endringer**

- MOVE-2192 Meir spesifikk feilmelding ved utgått sertifikat

## ServiceRegistry 2.1.5

10.11.2021

**Endringer**

- støtte for ny utgave av virksomhetssertifikatstandard (SEID v2) for Buypass-sertifikat.

### ServiceRegistry 2.1.4

14.06.2021

**Endringer**

- Utvidet oppslag til å kunne signalisere at DSF-oppslag ikke er nødvendig.
- Lagt til ytelsestest profil
- Støtte for å deaktivere cache ved ytelsetesting
- Måling av svartider for utgåande forespørsler.

### ServiceRegistry 2.1.3

29.04.2021

**Endringer**

- Versjonen legger til støtte for bruk av maskinporten-autentisering (i tillegg til OIDC-provider), da det er Maskinporten som vil benyttes fra integrasjonspunktet fom. versjon 2.2.1. Som en konsekvens av dette, måtte det også gjøres en endring i bruk av KRR og DSF, da endepunktene brukt frem til nå (oppslagstjenesten-rest) kun støttet OIDC provider. SR vil nå rute forespørsler med OIDC-provider- og maskinporten-tokens til henholdsvis oppslagstjenesten-rest og oppslagstjenesten-maskinporten, basert på hvilken issuer tokenet har.

---

### ServiceRegistry 2.1.1

20.01.2021

**Endringer**

- Tilrettelegging for at integrasjonspunktet skal kunne brukes i fire-hjørners modell, ved å introdusere støtte for plugins. Eksempelprosjekt: https://github.com/felleslosninger/efm-ip-plugin-example - Connect to preview
- Støtte for FIKS IO
- Validering av eget sertifikat, samt. sertifikat registrert i Virksert, både ved oppstart og sending av melding
- Ny raskere pollingoperasjon mot Altinn
- Asynkron sletteoperasjon i API for innkommende meldinger - mindre sårbar for nettverksfeil
- Innført støtte for JSON appender til stdout. Settes via property app.logger.stdoutAppender=JSON (default CONSOLE)
- Støtte for RFC5987 i name-attributt for filopplasting til utgående meldinger
- Nytt endepunkt for sletting av meldinger i status-API
- Introdusert logging av correlationId for meldingsflyt (og feil-logging)

**Feilrettinger**

- Oppslag mot KRR hvor mottakere mangler enten mobil eller epost vil ikke føre til feil under forsendelse, så lenge én av verdiene er satt (kun ett av mottakene for varsling er påkrevd)
- Rettet prefetching-feil i forsendelseskø (ActiveMQ), som kunne føre til at feilende forsendelser blokkerte køen
- Filtrering av innkommende meldinger fungerte ikke som forventet (API)
- Error-respons uten melding fra noark-klient førte til feilsituasjon
- Manglende timeout-config for serviceregistry-klient
- Fjernet logging-spam fra servicebus AMQP-klient under shutdown

[Detaljer](https://)

---

### ServiceRegistry 2.1.0

25.11.2020

**Endringer**:
Versjonen inneholder to primærendringer:

- Ny versjon av virksert klient som kun gjør CRL-validering (og ikke OCSP)
- FIKS IO-integrasjon

FIKS IO-integrasjonen vil ligge latent til den faktisk skal taes i bruk. Denne har et eget administrasjonsAPI for å håndtere mapping mellom eFormidlingsprosesser og FIKS-protokoller.

[Detaljer](https://)

---

### ServiceRegistry 2.0.8

01.07.2020

**Sertifikat**:
Legge til rette for nytt sertifikat i Serviceregistry fra 1. september 2020. Sertifikatendringa krever også minimum Integrasjonspunktet 2.1.2 for å unngå å måtte restarte integrasjonspunktet etter endring til det nye sertifikatet i Serviceregistry.

**Diverse**: Mindre endringer.

[Detaljer](https://difino.atlassian.net/secure/ReleaseNote.jspa?projectId=10000&version=10178)

---

### ServiceRegistry 2.0.6

05.03.2020

**Bugfix DPI**: Oppslag av personnummer for DPI via eFormidling feilet i 2.0.5. Feilretting.

[Detaljer](https://difino.atlassian.net/secure/ReleaseNote.jspa?projectId=10000&version=10175)

---

### ServiceRegistry 2.0.5

04.03.2020

**Avtalt-melding**:
Støtte for avtalt-melding i eFormidling. Krever også minimum Integrasjonspunktet 2.1.0

**Diverse**: Mindre endringer.

[Detaljer](https://difino.atlassian.net/secure/ReleaseNote.jspa?projectId=10000&version=10175)

---

### ServiceRegistry 2.0.4

28.01.2020

[Detaljer](https://difino.atlassian.net/secure/ReleaseNote.jspa?projectId=10000&version=10175)

---

## Virksert

### Virksert 1.8.0

22.11.2022

**Endringer**

- MOVE-2991 Commfides-test-sertifikat (Seid 2.0) vert ikkje aksepterte i test-profilen til VirkSert
- MOVE-3002 Oppgradere peppol-biblioteker i virksert

### Virksert 1.7.1

01.11.2022

**Endringer**

- MOVE-2987 Seid 2.0-sertifikat vert ikkje godteke av VirkSert

### Virksert 1.7.0

20.10.2022

**Endringer**

- MOVE-2967 Opplasting av verksemdssertifikat feilar

### Virksert 1.6.0

17.02.2022

**Endringer**

- MOVE-1992 Støtte for på-vegne-av DPO
- Diverse tekniske oppgaver

## Valgfrie komponenter

## KOSMOS

### KOSMOS 4.0.0

22.04.2026

- Ny versjon tilpasset Integrasjonspunkt v4 serien
- Krever Java 21 og en fungerende IPv4 installasjon

### KOSMOS 2.0.0

24.09.2025

- Sikkerhetsoppdateringer

### KOSMOS 1.2.0

07.11.2022

- Add option to append text to email subject

### KOSMOS 1.1.0

29.06.2021

KOSMOS lansert. "Kontinuerlige oppdateringar for sikker meldingsutveksling i offentleg sektor". Denne applikasjonen kan brukes i tradisjonelle servermiljø for å holde integrasjonspunktet oppdatert automatisk.

---
