---
title: På vegne av
description: ""
summary: ""
product: eFormidling
sidebar: eformidling_sidebar
---

En leverandør kan benytte ett integrasjonspunkt til å opptre på vegne av en eller flere virksomheter.

Et slikt oppsett krever at:

- Integrasjonspunktet konfigureres med leverandørens virksomhetssertifikat og organisasjonsnummer
- Leverandøren får nødvendige tilganger fra eFormidling
- Leverandøren får delegert tilganger fra virksomhetene leverandøren skal opptre på vegne av
- Integrasjonspunktets grensesnitt [eFormidling 2](integrasjonspunkt_eformidling2_api) brukes
- Ved sending av en melding må det angis hvilke av virksomhetene som er avsender
- Ved mottak av en meldingsstatus må den knyttes til rett melding hos rett avsender
- Ved mottak av en melding må den knyttes til rett melding hos rett avsender

For en beskrivelse av hvordan avsender angis, se `sender.identifier.value` under:
- [Standard Business Document Header (SBDH)](Dokumenttyper/standard_sbd#standard-business-document-header)

Hvordan en konfigurere på-vegne-av avhenger av den aktuelle meldingstjenesten.

## På vegne av for Altinn Digital Post (DPV)

Ved bruk av Altinn Digital Post har alle autoriserte avsendere lov å sende på vegne av andre. Altinn Digital Post
støtter derfor på vegne av uten noen som helst konfigurasjon eller delegering av tilganger.

## På vegne av for Digital Post til Innbyggere (DPI)

Ved bruk av Digital Post til Innbyggere benyttes autorisasjonsbevis fra Maskinporten til å autorisere avsender. Disse
autorisasjonsbevisene kan Maskinporten utstede til en leverandør på vegne av en kunde. Dette forutsetter at:

- Digdir har tildelt leverandøren tilgang til å sende Digital Post til Innbyggere
- Digdir har tildelt kunden tilgang til å sende Digital Post til Innbyggere
- Kunden har delegert sin tilgang til å sende Digital Post til Innbyggere til leverandøren
- Leverandøren har gitt Digdir beskjed om delegeringsforholdet mellom leverandøren og kunden

Oppsettet krever ingen ekstra konfigurasjon av integrasjonspunktet.

Virksomheten må delegere følgende tilgang til leverandøren ved hjelp av Altinn:

- `Delegere rettighet til å sende DPI-meldinger på vegne av virksomheten`

## På vegne av for KS SvarUt og SvarInn (DPF)

Oppsettet er forskjellig for sending (KS SvarUt) og mottak (KS SvarInn), og for SvarUt avhenger det av om
integrasjonspunktet bruker REST eller SOAP mot SvarUt (`difi.move.fiks.ut.type`). Alle egenskapene er beskrevet under:

- [Konfigurere KS SvarUt og SvarInn](../installasjon/installasjon#konfigurere-ks-svarut-og-svarinn-dpf)

### Sende på vegne av med SvarUt over REST

> Krever versjon 4.4.0 eller nyere av integrasjonspunktet og `difi.move.fiks.ut.type=rest`.

Med REST sendes forsendelsen fra kundens egen SvarUt-konto. Integrasjonspunktet autentiserer seg mot SvarUt med et
autorisasjonsbevis fra Maskinporten som er utstedt til leverandøren på vegne av kunden. Kunden trenger derfor ikke å gi
brukernavn og passord til leverandøren. Dette forutsetter at:

- Kunden har en SvarUt-konto i Fiks Forvaltning, og har gitt leverandøren konto-ID-en. Se
  [Konto-ID og REST-integrasjon](../installasjon/opprette_brukere#konto-id-og-rest-integrasjon)
- Kunden har delegert scopet `ks:fiks` til leverandøren ved hjelp av Altinn
- Kunden har gitt integrasjonen som skal brukes, sendetilgang på SvarUt-kontoen i Fiks Forvaltning. Se
  [Fiks-integrasjoner](https://developers.fiks.ks.no/felles/integrasjoner/) hos KS
- Leverandøren har satt opp SvarUt over REST for sin egen virksomhet, med `difi.move.fiks.ut.rest.kontoid`,
  `difi.move.fiks.ut.rest.integrasjon-id` og `difi.move.fiks.ut.rest.integrasjon-passord`

Hver kunde legges inn i konfigurasjonen med organisasjonsnummer (9 siffer, uten prefiks) og konto-ID:

```
difi.move.fiks.ut.rest.paa-vegne-av.991825827.kontoid=8d1e2f3a-4b5c-4d6e-9f70-8192a3b4c5d6
```

Integrasjonspunktet bruker da leverandørens integrasjon (`difi.move.fiks.ut.rest.integrasjon-id` og
`difi.move.fiks.ut.rest.integrasjon-passord`) også for kunden. Skal kundens egen integrasjon brukes i stedet, oppgis
både `integrasjon-id` og `integrasjon-passord` for kunden:

```
difi.move.fiks.ut.rest.paa-vegne-av.991825827.integrasjon-id=kundens-integrasjon-id
difi.move.fiks.ut.rest.paa-vegne-av.991825827.integrasjon-passord=kundens-integrasjon-passord
```

Merk:

- Leverandørens eget organisasjonsnummer (`difi.move.org.number`) skal ikke stå under
  `difi.move.fiks.ut.rest.paa-vegne-av`. Det bruker `difi.move.fiks.ut.rest.kontoid`.
- En melding med en avsender som verken er leverandøren selv eller står under `difi.move.fiks.ut.rest.paa-vegne-av`,
  blir avvist.
- Ved oppstart sjekker integrasjonspunktet tilgangen mot SvarUt for hver kunde. Mangler delegeringen for én av kundene,
  eller er integrasjonen feil, starter ikke integrasjonspunktet. Feilmeldingen sier hvilken virksomhet det gjelder. Feil
  konto-ID oppdages først ved sending.
- `difi.move.fiks.ut.paa-vegne-av.*` (brukernavn og passord) brukes ikke med REST.

### Sende på vegne av med SvarUt over SOAP

> NB! SOAP mot SvarUt avvikles. Innen 1. januar 2027 må alle ha tatt i bruk
> [REST](https://developers.fiks.ks.no/tjenester/svarut/avvikling-api/index.html) for SvarUt.

Med SOAP (`difi.move.fiks.ut.type=ws`, som er standardverdien) løses delegeringen ved at kunden gir sitt brukernavn og
passord til KS SvarUt til leverandøren. Organisasjonsnummer, brukernavn og passord for hver kunde oppgis i
`difi.move.fiks.ut.paa-vegne-av.*`.

### Motta på vegne av med SvarInn

KS SvarInn har ikke innebygd støtte for at en leverandør kan opptre på vegne av en kunde. Delegeringen løses ved at
kunden gir sitt brukernavn og passord til KS SvarInn til leverandøren. Organisasjonsnummer, brukernavn og passord for
hver kunde oppgis i `difi.move.fiks.inn.paa-vegne-av.*`. Dette er likt enten SvarUt brukes over REST eller SOAP.

## På vegne av for eFormidlings meldingstjeneste (DPO)

Hvordan dette settes opp er avhengig av hvilken versjon av integrasjonspunktet en bruker.

### Oppsett for eFormidling 4.0

Denne tar utgangspunkt i at en allerede har satt opp [system og systembruker](https://docs.digdir.no/docs/eFormidling/installasjon/opprette_brukere#opprette-bruker-for-altinn-formidling-kreves-av-eformidlings-meldingstjeneste) for orgnummeret som brukes i integrasjonspunktet.
Når det er gjort kan du følge denne guiden stegvis.

**JWT generator**<br>
Last ned Digdir sin [JWT generator](https://github.com/felleslosninger/jwt-grant-generator). Denne trengs for å generere access token.
En kan gjenbruke JKS/P12 sertifikat som en bruker i integrasjonspunktet.
<br>

Propertiesfilen skal se slik ut:
```
issuer=MOVE_IP_<orgnummer-inn-her>
audience=https://maskinporten.no/
scope=altinn:authentication/systemuser.request.write altinn:authentication/systemregister.write

keystore.file=path-til-din-keystore
keystore.password=keystore-passord
keystore.alias=keystore-alias
keystore.alias.password=alias-passord

token.endpoint=https://maskinporten.no/token
```
Kommando for å bygge å kjøre generatoren:
```
mvn package
java -jar target\jwt-grant-generator-1.1.0-SNAPSHOT-jar-with-dependencies.jar din-properties-fil.properties
```

Du vil da få et accesstoken som du skal bruke i forespørselen mot Altinn.
![]({{site.baseurl}}/images/eformidling/access_token.png)
<br>

**Systembrukerforespørsel**<br>
For systemID bruker du orgnummeret som systemet er opprettet på. For partyOrgNr bruker du orgnummeret du skal sende på-vegne-av.
```
curl -X POST "https://platform.altinn.no/authentication/api/v1/systemuser/request/vendor" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer DITT_ACCESS_TOKEN" \
  -d '{
  "externalReference": "<på-vegne-av-orgnummer-inn-her>",
  "systemId": "<hovedorgnummer-inn-her>_integrasjonspunkt",
  "partyOrgNo": "<på-vegne-av-orgnummer-inn-her>",
  "rights": [],
"accesspackages": [
    {
        "urn": "urn:altinn:accesspackage:informasjon-og-kommunikasjon"
    }
],
  "redirectUrl": ""
}'
```
Responsen skal være `201`:
```
{
    "id": "4f8078cf-da52-4455-a809-6951f455fb1e",
    "integrationTitle": "Integrasjonspunkt",
    "externalRef": "211056142",
    "systemId": "910999559_integrasjonspunkt",
    "partyOrgNo": "211056142",
    "rights": [],
    "accessPackages": [
        {
            "urn": "urn:altinn:accesspackage:informasjon-og-kommunikasjon"
        }
    ],
    "status": "New",
    "redirectUrl": "",
    "confirmUrl": "https://am.ui.tt02.altinn.no/accessmanagement/ui/systemuser/request?id=4f8078cf-da52-4455-a809-6951f455fb1e&DONTCHOOSEREPORTEE=true",
    "escalated": false,
    "created": "0001-01-01T00:00:00",
    "timedOut": false
}
```
<br>
På-vegne-av virksomheiten må så bruke `confirmUrl`til å godkjenne tilgangene (krever rollen Tilgangsstyring eller Daglig Leder). En kan bare sende URLen i klartekst.

Når tilgangene er bekreftet kan en legge på-vegne-av orgnummeret inn i propertiesfila slik:
```
difi.move.dpo.reportees[0].orgId=0192:311694049
difi.move.dpo.reportees[0].name=311694049

difi.move.dpo.reportees[1].orgId=0192:313711218
difi.move.dpo.reportees[1].name=313711218
```

### Oppsett for eFormidling 2.0 eller 3.0

For å sende på vegne av en annen virksomhet ved bruk av eFormidlings meldingstjeneste så må leverandøren opprette 
systembruker på leverandørens system i Altinn for hver av virksomhetene som leverandøren skal opptre på vegne av.

Organisasjonsnummer og systembruker for virksomhetene som integrasjonspunktet skal sende og motta på vegne av må oppgis i konfigurasjon.

Se `difi.move.dpo.reportees` under:

- [Konfigurere eFormidlings meldingstjeneste](../installasjon/installasjon#konfigurere-eformidlings-meldingstjeneste-dpo)

## På vegne av for eInnsyns meldingstjeneste (DPE)

I motsetning til de andre meldingstjenestene, så må leverandøren oppgis som avsender i SBDH ved bruk av eInnsyns
meldingstjeneste. På-vegne-av forholdet spesifiseres i forretningsmeldingen for publiseringen. Se:

- [Publisering](Dokumenttyper/publisering#forretningsmeldingen)

Leverandøren må gi eInnsyn beskjed om delegeringsforholdet mellom leverandøren og kunden.

Oppsettet krever ingen ekstra konfigurasjon av integrasjonspunktet.
