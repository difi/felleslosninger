---
title: Altinn Digital Post
description: ""
summary: ""
product: eFormidling
sidebar: eformidling_sidebar
---

eFormidling støtter følgende prosesser og dokumenttyper med meldingstjenesten Altinn Digital Post (DPV).

| **Prosess**                                                                         | **Dokumenttype**                              | **Eksempel**                                          |
|-------------------------------------------------------------------------------------|-----------------------------------------------|-------------------------------------------------------|
| [Saksbehandling](../../Funksjonalitet/saksbehandling)                               | [Arkivmelding](../Dokumenttyper/arkivmelding) | [Eksempel](../Eksempel/saksbehandling)                |
| [Taushetsbelagt saksbehandling](../../Funksjonalitet/taushetsbelagt_saksbehandling) | [Arkivmelding](../Dokumenttyper/arkivmelding) | [Eksempel](../Eksempel/taushetsbelagt_saksbehandling) |
| [Informasjon til innbygger](../../Funksjonalitet/informasjon_til_innbygger)         | [Digital DPV](../Dokumenttyper/digital_dpv)   | [Eksempel](../Eksempel/informasjon_til_innbygger)     |
| [Vedtak til innbygger](../../Funksjonalitet/vedtak_til_innbygger)                   | [Digital DPV](../Dokumenttyper/digital_dpv)   | [Eksempel](../Eksempel/vedtak_til_innbygger)          |

Om Altinn Digital Post er en del av en mottakers kapabiliteter eller ikke avhenger av flere faktorer slik som
beskrevet for den enkelte prosess.

For å bruke Altinn Digital Post må integrasjonspunktet konfigureres med nødvendige tilganger til APIet Altinn Digital
Post tilbyr.

Integrasjonspunktet omformer dokumenttypene arkivmelding og digital DPV til kall mot APIet Altinn Digital Post tilbyr.
Se dokumenttypene for detaljer. For saksbehandlingsprosessene (inkludert taushetsbelagt saksbehandling) omformes den
aktuelle prosessen til tilsvarende tjeneste i Altinn Digital Post slik at mottakende
virksomheter kan ha ulik tilgangsstyring avhengig av prosess.

Integrasjonspunktet omformer meldingsstatusene fra Altinn Digital Post til eFormidlings meldingsstatuser og
arkivmelding-kvittering.

Flytskisse for `arkivmelding`:

<div class="mermaid">
graph LR
A("fa:fa-user Saksbehandler") --> |Fylle inn| B("fa:fa-server Sak/arkiv")
B --> |Arkivmelding| C("fa:fa-server" Integrasjonspunktet)
C --> D("fa:fa-server Altinn Digital Post")
C --> |Status| B
C --> |Arkivmelding-kvittering| B
D --> C
</div>

Flytskisse for `digital DPV`:

<div class="mermaid">
graph LR
A("fa:fa-user Saksbehandler") --> |Fylle inn| B("fa:fa-server Sak/arkiv")
B --> |Digital DPV| C("fa:fa-server" Integrasjonspunktet)
C --> D("fa:fa-server Altinn Digital Post")
C --> |Status| B
D --> C
</div>

## Reservasjon ved post til innbyggere

Når dokumenttypen `digital_dpv` sendes til innbyggere, avhenger håndteringen av reservasjon mot digital post av
prosessen:

- På [informasjon til innbygger](../../Funksjonalitet/informasjon_til_innbygger)
  (`urn:no:difi:profile:digitalpost:info:ver1.0`) leveres meldingen til Altinn Digital Post selv om mottakeren er
  reservert.
- På [vedtak til innbygger](../../Funksjonalitet/vedtak_til_innbygger)
  (`urn:no:difi:profile:digitalpost:vedtak:ver1.0`) har en reservert mottaker ikke `digital_dpv` som kapabilitet.

Se [Reservasjon mot digital post](../Dokumenttyper/digital_dpv#reservasjon-mot-digital-post) for detaljer.

## Meldingsstatuser

Meldingsstatuser for meldinger sendt med Altinn Digital Post:

| Status    | Kommentar                                                                                                          | 
|-----------|--------------------------------------------------------------------------------------------------------------------|
| OPPRETTET | Integrasjonspunktet mottar eFormidling 2.0-melding fra sak-arkivsystem og oppretter en DPV-melding                         |
| SENDT     | Integrasjonspunkt har sendt forsendelsen til Altinn's DPV tjeneste og appreceipt blir levert tilbake til sak/arkiv |
| LEVERT    | Når DPV-melding er levert til Altinn sin DPV tjeneste og status blit oppdatert                                     | 
| LEST      | Når mottaker har åpnet og lest meldingen i Altinn, blir status oppdatert til LEST                                  | 

## Neste steg

- [Produktdokumentasjon for Altinn Digital Post](https://www.altinndigital.no/produkter/digital-post/) (ekstern lenke)
- [Teknisk dokumentasjon for Altinn 3 Digital Post](https://docs.altinn.studio/nb/correspondence/) (ekstern lenke)
- Flere [meldingstjenester](./)
