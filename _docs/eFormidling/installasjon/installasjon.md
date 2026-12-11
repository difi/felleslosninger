---
title: Installasjon
description: ""
summary: ""
product: eFormidling
sidebar: eformidling_sidebar
redirect_from: /eformidling_properties_config
---

Formålet med denne siden er å gjøre det enklest mulig å installere og konfigurere eFormidlings
integrasjonspunkt.

1. TOC
{:toc}

## Forutsetninger

Installasjon av eFormidlings integrasjonspunkt forutsetter at følgende punkt er gjennomført:

- [Forberede installasjon](forberede_installasjon)

## Docker-spesifikk konfigurasjon

Ved bruk av Docker må integrasjonspunktet konfigureres ved hjelp av miljøvariable.

Hvordan en spesifiserer konfigurasjonen avhenger av hvilke verktøy som brukes: docker-compose, Kubernetes
eller andre. Et par eksempler:

- [Eksempel på konfigurasjon med Kubernetes](Eksempel/installasjon_aks#7-integrasjonspunktet)
- [Eksempel på konfigurasjon med docker-compose](https://github.com/felleslosninger/efm-integrasjonspunkt/blob/main/docker-compose-TEMPLATE.yaml)

Integrasjonspunktets container-image er uten persistent volum. For å unngå tap av data ved f.eks. omstarter er det derfor
nødvendig å konfigurere:

- [Ekstern database](#ekstern-database)
- [Mellomlagring av meldinger til ekstern database](#mellomlagring-av-meldinger-til-ekstern-database)
- [Ekstern meldingskø](#meldingskø)
- [Valg av logging til fil ved bruk av container (docker / kubernetes)](#logging-til-fil-i-docker)

> **Note:** Integrasjonspunktets container-image bygges med Paketo Buildpacks som beregner hvor mye minne Java prosessen skal tildeles vha en [memory-calculator](https://paketo.io/docs/reference/java-reference/#memory-calculator) under oppstart.  Har du behov for å styre tildelingen av minne i et kontainerisert miljø som Kubernetes kan du benytte miljøvariabel `JAVA_TOOL_OPTIONS`, f.eks. slik `JAVA_TOOL_OPTIONS=-XX:MaxDirectMemorySize=256M`.

## Java-spesifikk konfigurasjon

Ved bruk av Java direkte kan integrasjonspunktet konfigureres ved hjelp av en konfigurasjonsfil,
Java-parametere eller miljøvariable.

1. Start med å opprette en mappe, for eksempel `c:\integrasjonspunkt`
2. Last så ned [integrasjonspunkt-local.properties]({{site.baseurl}}/resources/eformidling/integrasjonspunkt-local.txt) og lagre i overnevnte mappe
3. Last ned [integrasjonspunkt-[versjonsnummer].jar](../Introduksjon/last_ned#integrasjonspunktet)

eFormidling anbefaler å verifisere at `integrasjonspunkt-[versjon].jar` er fra Digitaliseringsdirektoratet.

- [Hvordan verifiserer jeg at jar-filen er fra Digitaliseringsdirektoratet?](../Selvhjelp/sporsmal_og_svar#hvordan-verifiserer-jeg-at-jar-filen-er-fra-digitaliseringsdirektoratet)

Når du er ferdig skal strukturen på området se slik ut:

```
c:/
|-- integrasjonspunkt/
   |-- integrasjonspunkt-local.properties
   |-- integrasjonspunkt-[versjon].jar
```

> Du må fjerne bort-kommentering (`#` i starten av en linje) fra `integrasjonspunkt-local.properties` for at
> den aktuelle konfigurasjonsegenskapen skal ha effekt.

I tillegg må integrasjonspunktet kjøres med nødvendige tilganger til å opprette filer og mapper på dette filområdet.

Ved bruk av Java direkte anbefales det at det konfigureres en bakgrunnstjeneste som starter og stopper
integrasjonspunktet når operativsystemet starter og stopper, og som ved behov kan startes og stoppes manuelt. Eksempel:

- [Kjøre integrasjonspunktet som en tjeneste (Windows)](Eksempel/start_og_stopp#alt-1-kjøre-integrasjonspunktet-som-en-tjeneste)
- [Kjøre integrasjonspunktet med task scheduler (Windows)](Eksempel/start_og_stopp#alt-3-kjøre-via-task-scheduler-med-minste-rettigheter)
- `systemctl`, `upstart` eller tilsvarende, avhengig av distribusjon (Linux)

Det er også mulig å starte og stoppe integrasjonspunktet manuelt:

- [Kjøre integrasjonspunktet fra kommandovindu](Eksempel/start_og_stopp#alt-2-kjøre-integrasjonspunktet-fra-kommandovindu)

## Konfigurer integrasjonspunktet

Før integrasjonspunktet kan startes må det konfigureres.

Det brukes ulike konvensjoner for navngiving av konfigurasjonsegenskaper avhengig av hvilke mekanisme som brukes for
konfigurasjon. Følgende varianter tilsvarer samme konfigurasjonsegenskap:

- `person.firstName`, `person.first-name` eller `person.first_name` (for konfigurasjonsfil og Java-parametere)
- `PERSON_FIRST_NAME` (for miljøvariable)

Ved behov for ekstra beskyttelse av virksomhetssertifikat, passord og andre hemmeligheter er det mulig å ta i bruk
Hashicorp Vault eller mekanismer som injiserer verdier til miljøvariable.

- [HashiCorp Vault](#hashicorp-vault)
- [Eksempel på installasjon av integrasjonspunktet på Azure](Eksempel/installasjon_aks) inneholder et eksempel på en
  mekanisme som injiserer verdier til miljøvariable

Vi anbefaler å konfigurere integrasjonspunktet i følgende rekkefølge:

1. Minimumskonfigurasjon for å få starte integrasjonspunktet
2. Frivillig konfigurasjon (f.eks. ekstern database)
3. En og en meldingstjeneste

> Vi anbefaler å konfigurere eFormidlings meldingstjeneste (DPO) før Altinn Digital Post (DPV) og KS SvarUt og SvarInn
> (DPF) for å sikre at virksomheten mottar post i sak- og arkivsystemet (og unngå fallback til Altinn Digital Post og
> KS SvarUt og SvarInn for virksomheter som ikke har konfigurert eFormidligs meldingstjeneste)

### Minimumskonfigurasjon

Integrasjonspunktet krever at virksomhetens virksomhetssertifikat er konfigurert.

| Egenskap                        | Beskrivelse                                                        | Standardverdi |
| ------------------------------- | ------------------------------------------------------------------ | ------------- |
| difi.move.org.number            | Organisasjonsnummer til din organisasjon (9 siffer)                | (ingen)       |
| difi.move.org.keystore.alias    | Alias (navn) for virksomhetssertifikat i keystore (case sensitivt) | (ingen)       |
| difi.move.org.keystore.password | Passord for virksomhetssertifikat og keystore                      | (ingen)       |
| difi.move.org.keystore.path     | Sti til keystore                                                   | (ingen)       |
| difi.move.org.keystore.type     | Format for keystore (`PKCS12` eller `JKS`)                         | PKCS12        |

Eksempel:

```
difi.move.org.number=991825827
difi.move.org.keystore.alias=myalias
difi.move.org.keystore.password=mypassword
difi.move.org.keystore.path=file:c:/integrasjonspunkt/keystore.p12
difi.move.org.keystore.type=PKCS12
```

#### Ekstern database

_Påkrevd_

Integrasjonspunktet støtter tilkobling til følgende databaser: MySQL, PostgreSQL, Microsoft SQL Server og H2 (filbasert).
Det er ikke lenger innebygd støtte for H2 som standard – du må nå eksplisitt konfigurere databasen du ønsker å bruke.

> Anbefaling: Det anbefales å bruke en ekstern database (MySQL, PostgreSQL eller MSSQL), spesielt i produksjon og ved bruk av Docker, for å unngå risiko for datatap ved omstart eller oppdatering av container.

| Egenskap                 | Beskrivelse                                                                                           | Standardverdi |
| ------------------------ | ----------------------------------------------------------------------------------------------------- | ------------- |
| difi.datasource.url      | Sti til databasen                                                                                     | (ingen)       |
| difi.datasource.username | Brukernavn for databasen | sa            |
| difi.datasource.password | Passord for databasebrukaren    | (ingen)       |

Eksempel (MariaDB)
```properties
difi.datasource.url=jdbc:mariadb://mydatabaseserver:3306/mydatabase?serverTimezone=UTC
difi.datasource.username=myuser
difi.datasource.password=mypassword
```

Eksempel (MySQL):
```properties
difi.datasource.url=jdbc:mysql://mydatabaseserver:3306/mydatabase?serverTimezone=UTC
difi.datasource.username=myuser
difi.datasource.password=mypassword
```

Eksempel (Postgres):
```properties
difi.datasource.url=jdbc:postgresql://mydatabaseserver:5432/mydatabase
difi.datasource.username=myuser
difi.datasource.password=mypassword
```

Eksempel (MSSQL):
```properties
difi.datasource.url=jdbc:sqlserver://mydatabaseserver:1433;databaseName=mydatabase
difi.datasource.username=myuser
difi.datasource.password=mypassword
```

Eksempel (H2):
```properties
difi.datasource.url=jdbc:h2:file:/opt/data/integrasjonspunkt
difi.datasource.username=sa
difi.datasource.password=
```

#### Meldingskø

_Påkrevd_

Integrasjonspunktet bruker ikke lenger en intern meldingskø som standard. Du må nå eksplisitt konfigurere en meldingskø.  
Kun ActiveMQ støttes.

> Anbefaling: Det anbefales å bruke en ekstern ActiveMQ-instans, spesielt ved bruk av Docker, for å unngå risiko for datatap ved omstart eller containeroppdatering.

| Egenskap                 | Beskrivelse             | Standardverdi |
| ------------------------ | ----------------------- | ------------- |
| difi.activemq.broker-url | Sti til ActiveMQ        | (ingen)       |
| difi.activemq.user       | Brukernavn for ActiveMQ | (ingen)       |
| difi.activemq.password   | Passord for ActiveMQ    | (ingen)       |

Eksempel ekstern ActiveMQ:

```
difi.activemq.broker-url=tcp://localhost:61616
difi.activemq.user=myuser
difi.activemq.password=mypassword
```

Eksempel intern ActiveMQ:

> Merk: vm://localhost starter en lokal ActiveMQ-instans i samme JVM-prosess, og egner seg kun for utvikling eller enkel testing.

```
difi.activemq.broker-url=vm://localhost
difi.activemq.user=myuser
difi.activemq.password=mypassword
```

#### Logging til fil i docker

Her må man ta et aktivt valg.

Om man ønsker å logge til fil når man benytter container image, så må man mounte opp et volum til mappen loggen havner, eksempelvis kan dette gjøres i docker-compose slik: 
```
    volumes:
      - /sti/på/din/data/logs:/workspace/integrasjonspunkt-logs/
```

om man ikke ønsker å logge til fil i containeren, setter man følgende miljøvariabler tomme :

```
logging.file.path=
logging.file.name=
```

#### Miljø (produksjon eller test)
Det må spesifiseres om integrasjonspunktet skal kjøre med produksjonsmiljø eller test(staging)miljø.

Tilgjengelige miljø:

- [eForidling Produksjon](../Miljo/produksjon)
- [eFormidling Test](../Miljo/test)


| Egenskap               | Beskrivelse                                                                                                                                                  | Standardverdi |
|------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| spring.profiles.active | Produksjon (`production`) eller test (`staging`). Må spesifiseres som miljøvariabel eller Java-parameter. Kan ikke spesifiseres som del av konfigurasjonsfil.  | (ingen)       |

Eksempel:

```
java -jar -Dspring.profiles.active=staging integrasjonspunkt-2.8.3.jar
```


### Valgfri konfigurasjon

#### Hashicorp Vault

_Valgfritt_

Hashicorp Vault gjør det mulig å beskytte virksomhetssertifikat, passord og andre hemmeligheter. Dokumentasjon for
HashiCorp Vault finnes på [https://www.vaultproject.io/](https://www.vaultproject.io/).

| Egenskap            | Beskrivelse                                                                                                                         | Standardverdi |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| vault.uri           | Sti HashiCorp Vaults grensesnitt                                                                                                    | (ingen)       |
| vault.token         | Token for autentisering mot HashiCorp Vaults grensesnitt (integrasjonspunktet støtter bare token-autentisering mot HashiCorp Vault) | (ingen)       |
| vault.path          | Vault-sti til tekstlige hemmeligheter (f.eks. passord)                                                                              | (ingen)       |
| vault.resource-path | Vault-sti til binære hemmeligheter (f.eks. keystore med virksomhetssertifikat)                                                      | (ingen)       |

Eksempel:

```
vault.uri=http://localhost:8200
vault.token=s.7NP3IvIjdpHqaInbNQD4NpIY
vault.path=secret/move
vault.resource-path=secret/resourceleve
```

For å legge hemmeligheter i HashiCorp Vault kan følgende kommandoer brukes:

```
vault kv put secret/move difi.move.org.keystore.password=mypassword difi.move.dpo.password=mypassword
$ vault kv put secret/resource keystore="$(base64 keystore.jks)"
```

Ved bruk av tekstlige hemmeligheter overstyrer disse eventuelle tilsvarende hemmeligheter satt i konfigurasjon. Ved
bruk av binære hemmeligheter må disse refereres i konfigurasjon som i eksempelet under:

```
difi.move.org.keystore.path=vault:keystore
```

#### Mellomlagring av meldinger til ekstern database

_Valgfritt_

Integrasjonspunktet mellomlagrer meldinger til fil som standard. Dette er mulig å bytte ut med mellomlagring til
database. Ved bruk av Docker må en slå på mellomlagring til database for å unngå risiko for datatap ved f.eks.
omstarter.

| Egenskap                            | Beskrivelse                                                                                                             | Standardverdi |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ------------- |
| difi.move.nextmove.useDbPersistence | Slår på/av mellomlagring av meldinger til database. Meldinger mellomlagres til fil istedenfor dersom denne er slått av. | false         |

Eksempel:

```
difi.move.nextmove.useDbPersistence=true
```

#### Transportsikring

_Valgfritt_

Integrasjonspunktet er designet for å kjøre i et lukket miljø som kun gir tilgang til autoriserte systemer og brukere. Likevel er det anbefalt å sikre kommunikasjonen med HTTPS. Som standard er transportsikring (HTTPS) aktivert. Det er mulig å deaktivere dette ved behov. Krever TSL/SSL sertifikat - kan være selvsignert.

| Egenskap                    | Beskrivelse                                                               | Standardverdi |
| --------------------------- | ------------------------------------------------------------------------- | ------------- |
| difi.ssl.enabled            | Skrur på/av `HTTPS` transportsikring for integrasjonspunktets grensesnitt | true          |
| difi.ssl.key-store-type     | Format for keystore (`PKCS12` eller `JKS`)                                | (ingen)       |
| difi.ssl.key-store          | Sti til keystore                                                          | (ingen)       |
| difi.ssl.key-store-password | Passord for keystore                                                      | (ingen)       |
| difi.ssl.key-alias          | Alias (navn) for `TLS`-sertifikat i keystore (case sensitivt)             | (ingen)       |

Eksempel:

```
difi.ssl.enabled=true
difi.ssl.key-store-type=PKCS12
difi.ssl.key-store=file:c:/integrasjonspunkt/https.p12
difi.ssl.key-store-password=mypassword
difi.ssl.key-alias=myalias
```

**NB!:**
Dersom en bruker et selvsignert SSL sertifikat må dette legges inn i Java Trust Store (cacerts).
I hostfilen til server må en registrere IP-adressen til det som blir hostname til integrasjonspunktet.

#### HTTP Basic Auth

_Valgfritt_

Integrasjonspunktet er designet for å kjøre i et lukket miljø som bare gir autoriserte system og brukere tilgang til
grensesnittene som tilbys av integrasjonspunktet. Som standard er grensesnittet beskyttet av autentisering. Dette kan deaktiveres dersom det er nødvendig.
Det er bare autentiseringsmekanismen `HTTP basic auth` som støttes.

| Egenskap                    | Beskrivelse                                                        | Standardverdi |
| --------------------------- | ------------------------------------------------------------------ | ------------- |
| difi.security.enable        | Skrur på/av `HTTP basic auth` for integrasjonspunktets grensesnitt | true          |
| difi.security.user.name     | Brukernavn for `HTTP basic auth`                                   | (ingen)       |
| difi.security.user.password | Passord for `HTTP basic auth`                                      | (ingen)       |

Eksempel:

```
difi.security.enable=true
difi.security.user.name=myusername
difi.security.user.password=mypassword
```

#### Levetid for meldinger

_Valgfritt_

Integrasjonspunktet er designet for å tåle at meldingstjenestene som brukes kan ha nedetid og andre driftsproblemer uten
at dette skal medføre at levering av meldinger feiler.

| Egenskap                             | Beskrivelse                                                                                                                                                           | Standardverdi |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| difi.move.nextmove.default-ttl-hours | Tid i timer integrasjonspunktet prøver å levere en utgående melding før denne får status LEVETID_UTLOPT og må sendes på nytt eller håndteres på annet vis av avsender | 24            |

En kan også sette levetid per meldingstype dersom det er ønskelig:

```
difi.move.dpo.default-ttl-hours  # For meldingstypen DPO
difi.move.dpv.default-ttl-hours  # For meldingstypen DPV
difi.move.dpi.default-ttl-hours  # For meldingstypen DPI
difi.move.fiks.ut.default-ttl-hours  # For meldingstypen DPF
difi.move.nextmove.serviceBus.default-ttl-hours  # For meldingstypen DPE (einnsyn)
```

#### Kapasitet

_Valgfritt_

Standardoppsettet for integrasjonspunktet har vanligvis god kapasitet. Ved utsending av store volum (fra ~ 50 000 daglige
meldinger) kan det være aktuelt å finjustere integrasjonspunktet for å øke kapasiteten:

- øke samtidigheten for utgående meldinger
- senke hyppighet for innhenting av meldingsstatuser
- slå av oppslag i det sentrale folkeregister (DSF) dersom dette ikke trengs
- øke tilgjengelige ressurser for integrasjonspunktet: minne, disk (IO og kapasitet), CPU og nettverk

| Egenskap                               | Beskrivelse                                                                                                               | Standardverdi    |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ---------------- |
| difi.move.feature.statusQueueIncludes  | Hvilke meldingstjenester (DPI, DPV, DPF, DPO og DPE) som skal eksponere meldinger til eventuelle webhook-abonnementer     | (ingen)          |
| difi.move.nextmove.statusPollingCron   | Hvor ofte en sjekker etter meldingsstatus i DPF, DPI og DPV                                                               | 0 \* \* \* \* \* |
| difi.move.feature.enableDsfPrintLookup | Slår på/av oppslag av postadresse i DSF. Kan slås av dersom en ikke trenger postadresse                                   | true             |
| difi.move.queue.concurrency            | Samtidighet ved behandling av utgående meldinger                                                                          | 10               |

Eksempel:

```
difi.move.nextmove.statusPollingCron=0 0/10 * * * *
difi.move.feature.enableDsfPrintLookup=false
difi.move.queue.concurrency=20
```

#### Webhook-abonnement

Som standard blir ingen meldinger videreformidlet til webhook-abonnement. Dette må konfigureres.

| Egenskap                              | Beskrivelse                                                                                                               | Standardverdi |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------- |
| difi.move.feature.statusQueueIncludes | Hvilke meldingstjenester (DPI, DPV, DPF, DPO og DPE) som skal eksponere meldinger til eventuelle webhook-abonnementer     | (ingen)       |

Eksempel:

```
difi.move.feature.statusQueueIncludes=DPI,DPV
```

#### Port

_Valgfritt_

| Egenskap    | Beskrivelse                               | Standardverdi |
| ----------- | ----------------------------------------- | ------------- |
| server.port | Port for integrasjonspunktets grensesnitt | 9093          |

Eksempel:

```
server.port=80
```

#### Støttetjenester

_Valgfritt_

Integrasjonspunktet tilbyr en del støttetjenester som eksponerer helsestatus, konfigurasjon og annet. Fra v4.2.2 er
bare et utvalg av disse tilgjengelige som standard. Listen kan utvides, begrenses eller slås helt av dersom en ønsker
dette.

- [Støttetjenester](../Selvhjelp/feilsoking#støttetjenester)

| Egenskap                                  | Beskrivelse                                                                                       | Standardverdi                                                                      |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| management.endpoints.web.exposure.include | Angir hvilke støttetjenester som skal være tilgjengelige (`*` for alle eller kommaseparert liste) | health,info,metrics,prometheus,caches,logfile,loggers (`*` til og med v4.2.1)      |
| management.endpoint.health.show-details   | Angir om helseendepunktet skal vise detaljer utover enkel status (`always` eller `never`)         | always                                                                             |

##### Automatisk oppgradering (KOSMOS) krever `shutdown`
{: #støttetjenester-kosmos}

[Automatisk oppgradering](automatisk_oppgradering) krever at støttetjenestene `info`, `health` og `shutdown` er
tilgjengelige. KOSMOS stopper integrasjonspunktet via `/manage/shutdown` når det skal oppgraderes.

**Fra v4.2.2 er ikke `shutdown` med i standardverdien.** Bruker du KOSMOS, må du derfor selv legge til `shutdown` i
`integrasjonspunkt-local.properties`. Ellers klarer ikke KOSMOS å stoppe integrasjonspunktet, og oppgraderingen kan
feile.

Eksempel som beholder standardverdien og legger til `shutdown`:

```
management.endpoints.web.exposure.include=health,info,metrics,prometheus,caches,logfile,loggers,shutdown
```

Verdien erstatter standardverdien. Støttetjenester du utelater fra listen, blir utilgjengelige. Start
integrasjonspunktet på nytt etter endringen.

#### E-post

_Valgfritt_

Ved bruk av KS SvarInn så kan integrasjonspunktet håndtere feil ved behandling av innkommende meldinger ved å sende en
e-post. Dette fordi det kan oppstå uforutsette problem med konvertering av meldinger mellom KS FIKS og
eFormidling.

I disse tilfellene er det nødvendig å konfigurere e-post.

| Egenskap                       | Beskrivelse                                       | Standardverdi |
| ------------------------------ | ------------------------------------------------- | ------------- |
| difi.move.mail.smtpHost        | Host navn                                         | (ingen)       |
| difi.move.mail.smtpPort        | Portnummer                                        | (ingen)       |
| difi.move.mail.receiverAddress | E-postadresse til postmottaket                    | (ingen)       |
| difi.move.mail.senderAddress   | E-postadresse for avsender (intern e-postadresse) | (ingen)       |
| difi.move.mail.enableAuth      | Slår på/av autentisering mot epost-server         | false         |
| difi.move.mail.username        | Brukernavn til autentisering mot epost-server     | (ingen)       |
| difi.move.mail.password        | Brukernavn til autentisering mot epost-server     | (ingen)       |
| difi.move.mail.trust           | Må settes til ${difi.move.mail.smtpHost}          | (ingen)       |

Eksempel:

```
difi.move.mail.smtpHost=localhost
difi.move.mail.smtpPort=25
difi.move.mail.receiverAddress=postmottak@virksomheten.no
difi.move.mail.senderAddress=integrasjonspunkt@virksomheten.no
difi.move.mail.trust=${difi.move.mail.smtpHost}
```

### Meldingstjenester

#### Konfigurere eFormidlings meldingstjeneste (DPO)

> Før DPO tjenesten kan tas i bruk må du først opprette et system og en systembruker i Altinn.
> Se detaljer om dette i [opprette bruker for Altinn Formidling](opprette_brukere#opprette-bruker-for-altinn-formidling-kreves-av-eformidlings-meldingstjeneste)
>
> Sjå video om oppretting av system og systembruker [her](https://samarbeid.digdir.no/eformidling/eformidling-stegvis-guide-overgang-til-integrasjonspunkt-40/3573)


| Egenskap                            | Beskrivelse                                                                                                              | Standardverdi |
|-------------------------------------|--------------------------------------------------------------------------------------------------------------------------|---------------|
| difi.move.feature.enableDPO         | Slår på/av støtte for eFormidlings meldingstjeneste (true/false)                                                         | false         |
| difi.move.dpo.message-channel       | Identifikator for meldingskanal, maks 25 tegn                                                                            | (ingen)       |
| difi.move.dpo.systemName            | Navn på systemet du har opprettet i Altinn for ditt Integrasjonspunkt, eks <<orgnr>>_integrasjonspunkt                   | (ingen)       | 
| difi.move.dpo.systemUser.orgId      | Din egen organisasjons landskode og organisasjonsnummer på formatet: <<landskode>>:<<orgnr>> Landskode for norge er 0192 | (ingen)       | 
| difi.move.dpo.systemUser.name       | Din egen organisasjons systembruker navn                                                                                 | (ingen)       | 
| difi.move.dpo.reportees[0..n].orgId | Landskode og organisasjonsnummer til organisasjon en skal sende og motta på vegne av                                     | (ingen)       |
| difi.move.dpo.reportees[0..n].name  | Navn på systembruker til organisasjon en skal sende og motta på vegne av                                                 | (ingen)       |


Eksempel:

```properties
difi.move.feature.enableDPO=true
difi.move.dpo.systemName=823456788_integrasjonspunkt
difi.move.dpo.systemUser.orgId=0192:823456788
difi.move.dpo.systemUser.name=823456788_integrasjonspunkt_systembruker_823456788

# dersom du skal sende på vegne av flere organisasjoner lister du dem opp som reportees
difi.move.dpo.reportees[0].orgId=0192:123456789
difi.move.dpo.reportees[0].name=systembruker_navnet_for_123456789
difi.move.dpo.reportees[1].orgId=0192:223456789
difi.move.dpo.reportees[1].name=systembruker_navnet_for_223456789
```

#### Konfigurere eInnsyns meldingstjeneste (DPE)

> Før eInnsyns meldingstjeneste kan tas i bruk må Digdir aktivere den sentralt.
>
> Send forespørsel om dette til <a href="mailto:servicedesk@digdir.no">servicedesk@digdir.no</a>

| Egenskap                                | Beskrivelse                                         | Standardverdi |
| --------------------------------------- | --------------------------------------------------- | ------------- |
| difi.move.feature.enableDPE             | Slår på/av støtte for eFormidlings meldingstjeneste | false         |
| difi.move.nextmove.serviceBus.batchRead | Slår på/av ytelsesforbedring (batch read med AMQP)  | false         |

Eksempel:

```
difi.move.feature.enableDPE=true
```

#### Konfigurere KS SvarUt og SvarInn (DPF)

KS SvarUt og SvarInn krever hver sin bruker:

- [Opprette brukere i KS SvarUt og SvarInn](opprette_brukere#opprette-brukere-for-ks-svarut-og-svarinn)

> NB! Innen 1. januar 2027 må alle kundar ha tatt i bruk [REST v2/v3](https://developers.fiks.ks.no/tjenester/svarut/avvikling-api/index.html) for SvarUt. Guiden over er oppdatert med fremgangsmåte. Husk å fjerne gammel SOAP brukernavn og passord fra config ellers vil ein få feilmelding!

| Egenskap                                         | Beskrivelse                                                                                                             | Standardverdi |
|--------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|---------------|
| difi.move.feature.enableDPF                      | Slår på/av støtte for KS SvarUt og SvarInn                                                                              | false         |
| difi.move.fiks.ut.type                     | API som brukes mot KS SvarUt: `ws` (SOAP, avvikles 1. januar 2027) eller `rest`                                        | ws         |
| difi.move.fiks.ut.rest.kontoid                      | Konto-ID i FIKS Forvaltning                                                                             | (ingen)         |
| difi.move.fiks.ut.rest.integrasjon-id                       | REST Brukernavn for KS SvarUt (avsender)                                                                                     | (ingen)       |
| difi.move.fiks.ut.rest.integrasjon-passord                       | REST Passord for KS SvarUt (avsender)                                                                                        | (ingen)       |
| difi.move.fiks.ut.konteringsKode                 | Kode som beskriver faktureringskonto for forsendelsen                                                                   | (ingen)       |
| difi.move.fiks.ut.ekskluderesFraPrint            | Dette dokumentet blir ikke med i utskrift av forsendelsen. Brukes til filer som kun er interessant for digital levering. Ved å oppgi `*` ekskluderes alle filer bortsett fra PDF fra print. | (ingen)       |
| difi.move.fiks.ut.kunDigitalLevering             | SvarUt leverer kun digitalt, ingen print og postlegging. Hvis dokumentet ikke kan leveres digital blir det ikke levert. | (ingen)       |
| difi.move.fiks.ut.rest.paa-vegne-av.&lt;orgnr&gt;.kontoid | Kun REST: Konto-ID i FIKS Forvaltning for virksomheten det sendes på vegne av. Organisasjonsnummer med 9 siffer, uten prefiks (flere virksomheter kan oppgis). Krever versjon 4.4.0 eller nyere | (ingen)       |
| difi.move.fiks.ut.rest.paa-vegne-av.&lt;orgnr&gt;.integrasjon-id | Kun REST: Integrasjons-ID for virksomheten det sendes på vegne av. Valgfri. Settes den ikke, brukes `difi.move.fiks.ut.rest.integrasjon-id` | (ingen)       |
| difi.move.fiks.ut.rest.paa-vegne-av.&lt;orgnr&gt;.integrasjon-passord | Kun REST: Passord til integrasjonen over. Må settes når `integrasjon-id` er satt | (ingen)       |
| difi.move.fiks.ut.paa-vegne-av.&lt;orgnr&gt;.username  | Kun SOAP: Brukernavn for KS SvarUt (avsender) for virksomhet gitt organisasjonsnummer (flere virksomheter kan oppgis). Brukes ikke med REST | (ingen)       |
| difi.move.fiks.ut.paa-vegne-av.&lt;orgnr&gt;.password  | Kun SOAP: Passord for KS SvarUt (avsender) for virksomhet gitt organisasjonsnummer (flere virksomheter kan oppgis). Brukes ikke med REST | (ingen)       |
| difi.move.fiks.inn.username                      | Brukernavn for KS SvarInn (mottakersystem)                                                                              | (ingen)       |
| difi.move.fiks.inn.password                      | Passord for KS SvarInn (mottakersystem)                                                                                 | (ingen)       |
| difi.move.fiks.inn.mailOnError                   | Slår på/av utsending av e-post ved feil (krever at [e-post](#e-post) er konfigurert)                                    | true          |
| difi.move.fiks.inn.fallbackSenderOrgNr           | Organisasjonsnummer som blir brukt når meldinger fra SvarInn mangler organisasjonsnummer (ved bruk av eDialog)          | (ingen)       |
| difi.move.fiks.inn.enable                        | Slår på/av støtte for KS SvarInn                                                                                        | true          |
| difi.move.fiks.inn.mailSubject                   | Melding hentet fra SvarInn med utilstrekkelig metadata for levering via BestEdu (integrasjon som ble fjernet høsten 2025)                                         | (ingen)       |
| difi.move.fiks.inn.paa-vegne-av.&lt;orgnr&gt;.username | Brukernavn for SvarInn (mottakersystem) for virksomhet gitt organisasjonsnummer (flere virksomheter kan oppgis)         | (ingen)       |
| difi.move.fiks.inn.paa-vegne-av.&lt;orgnr&gt;.password | Passord  for SvarInn (mottakersystem) for virksomhet gitt organisasjonsnummer (flere virksomheter kan oppgis)           | (ingen)       |

Eksempel (oppdatert med REST v2/v3 - 10.11.2026):

```
difi.move.feature.enableDPF=true
difi.move.fiks.inn.username=myusername
difi.move.fiks.inn.password=mypassword
difi.move.fiks.ut.type=rest
difi.move.fiks.ut.rest.kontoid=mykontoid   
difi.move.fiks.ut.rest.integrasjon-id=myintegrasjonid
difi.move.fiks.ut.rest.integrasjon-passord=myintegrasjonpassword
difi.move.fiks.inn.mailOnError=false
```

Eksempel på oppsett for å sende og motta på vegne av to virksomheter med SvarUt over REST (krever versjon 4.4.0 eller
nyere). Den første virksomheten bruker integrasjonen i `difi.move.fiks.ut.rest.integrasjon-id`, den andre bruker sin egen. Se
[På vegne av for KS SvarUt og SvarInn](../Utvikling/pa_vegne_av#på-vegne-av-for-ks-svarut-og-svarinn-dpf) for hva som
må være på plass hos virksomhetene:

```
difi.move.feature.enableDPF=true
difi.move.fiks.ut.type=rest
difi.move.fiks.ut.rest.kontoid=mykontoid
difi.move.fiks.ut.rest.integrasjon-id=myintegrasjonid
difi.move.fiks.ut.rest.integrasjon-passord=myintegrasjonpassword
difi.move.fiks.ut.rest.paa-vegne-av.991825827.kontoid=kontoid-for-991825827
difi.move.fiks.inn.paa-vegne-av.991825827.username=myusername2
difi.move.fiks.inn.paa-vegne-av.991825827.password=mypassword2
difi.move.fiks.ut.rest.paa-vegne-av.986252932.kontoid=kontoid-for-986252932
difi.move.fiks.ut.rest.paa-vegne-av.986252932.integrasjon-id=integrasjonid-for-986252932
difi.move.fiks.ut.rest.paa-vegne-av.986252932.integrasjon-passord=integrasjonpassord-for-986252932
difi.move.fiks.inn.paa-vegne-av.986252932.username=myusername2
difi.move.fiks.inn.paa-vegne-av.986252932.password=mypassword2
```

Tilsvarende oppsett med SvarUt over SOAP (`difi.move.fiks.ut.type=ws`, avvikles 1. januar 2027):

```
difi.move.feature.enableDPF=true
difi.move.fiks.ut.paa-vegne-av.991825827.username=myusername
difi.move.fiks.ut.paa-vegne-av.991825827.password=mypassword
difi.move.fiks.inn.paa-vegne-av.991825827.username=myusername2
difi.move.fiks.inn.paa-vegne-av.991825827.password=mypassword2
difi.move.fiks.ut.paa-vegne-av.986252932.username=myusername
difi.move.fiks.ut.paa-vegne-av.986252932.password=mypassword
difi.move.fiks.inn.paa-vegne-av.986252932.username=myusername2
difi.move.fiks.inn.paa-vegne-av.986252932.password=mypassword2
```

#### Konfigurere Altinn Digital Post (DPV)

> Før DPV tjenesten kan tas i bruk må du ha en maskinporten client med rett scope og du må
> rulles inn i tilgangslisten for DPV.  Send forespørsel om dette til servicedesk@digdir.no

| Egenskap                                | Beskrivelse                                                                                               | Standardverdi |
| --------------------------------------- |-----------------------------------------------------------------------------------------------------------| ----- |
| difi.move.feature.enableDPV             | Slår på/av støtte for Altinn Digital Post (true/false)                                                    | false |
| difi.move.dpv.notificationText          | Standard tekst i epost og mobilvarsel (ikke mulig å skille mellom mobil og epost)                         | $correspondenceRecipientName$: Du har mottatt en melding fra $reporterName$. |
| difi.move.dpv.sensitiveNotificationText | Standard tekst i epost og mobilvarsel (ikke mulig å skille mellom mobil og epost) for sensitive meldinger | $correspondenceRecipientName$, har mottatt en taushetsbelagt melding fra $reporterName$. For \u00E5 f\u00E5 tilgang til meldingen, er det n\u00F8dvendig at noen i $correspondenceRecipientName$ har f\u00E5tt tildelt rollen \u00ABTaushetsbelagt post fra det offentlige\u00BB i Altinn. Dersom dere er usikre p\u00E5 om noen har slik tilgang, anbefaler vi sterkt at dette sjekkes. Les mer om \u00E5 gi tilgang til rollen \u00ABTaushetsbelagt post\u00BB p\u00E5 Altinns nettsider. |
| difi.move.dpv.email-subject             | Emne på epostvarslet                                                                                      | Melding mottatt i Altinn |
| difi.move.dpv.notifyEmail               | Slår på/av varsling til e-post som standard                                                               | true|
| difi.move.dpv.notifySms                 | Slår på/av varsling til SMS som standard                                                                  | true|
| difi.move.dpv.enableDueDate             | Slår på/av visuell svarfrist i Altinn Digital Post for sendte meldinger som standard                      | true|
| difi.move.dpv.daysToReply               | Standard antall dager til svarfrist i Altinn Digital Post                                                 | 7|

Eksempel:

```
difi.move.feature.enableDPV=true
difi.move.dpv.enableDueDate=false
difi.move.dpv.email-subject=Melding mottatt i Altinn
```

#### Konfigurere Digital Post til Innbyggere (DPI)

> Før Digital Post til Innbyggere kan tas i bruk må Digdir aktivere den sentralt.
>
> Send forespørsel om dette til <a href="mailto:servicedesk@digdir.no">servicedesk@digdir.no</a>

| Egenskap                                       | Beskrivelse                                                                                                                                                                                            | Standardverdi                                        |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------- |
| difi.move.feature.enableDPI                    | Slår på/av støtte for Digital Post til Innbyggere                                                                                                                                                      | false                                                |
| difi.move.dpi.mpcId                            | Kanal for å lese DPI-kvitteringer, bør brukes dersom flere instanser av integrasjonspunktet                                                                                                            | no.difi.move.integrasjonspunkt                       |
| difi.move.dpi.mpcConcurrency                   | Antall kanaler for å lese DPI-kvitteringer                                                                                                                                                             | 1                                                    |
| difi.move.dpi.mpcIdListe                       | Denne overstyrer kombinasjonen av mpcId + mpcConcurrency dersom den er satt. De kanalene som listes opp her vil bli brukt ved polling av DPI-kvitteringer                                              | difi.move.dpi.mpcIdListe[0]=id1                      |
| difi.move.dpi.avsenderidentifikatorListe       | Ved polling av DPI-kvitteringer brukes denne for å indikere at man kun ønsker kvitteringer med gitt avsenderindikator                                                                                  | difi.move.dpi.avsenderidentifikatorListe[0]=ai1      |
| difi.move.dpi.pollWithoutAvsenderidentifikator | Om det skal polles etter kvitteringer uten bruk av avsenderindikator                                                                                                                                   | true                                                 |
| difi.move.dpi.receipt-type                     | Mulige verdier er: json                                                                                                                                                                                | json                                                 |
| difi.move.dpi.krr-print-url                    | URL til metadata for utskriftstjenesten levert av Skatteetaten. `https://kontaktregisteret.no/rest/v2/printSertifikat`. For testmiljø bruk `https://test.kontaktregisteret.no/rest/v2/printSertifikat` | https://kontaktregisteret.no/rest/v2/printSertifikat |

Dersom en skal bruke DPI`s proxy-klientbiblioteket, se gjerne:

- [Hva skal til for at proxy-klientbiblioteket for Digital Post til Innbyggere skal fungere?](../Selvhjelp/sporsmal_og_svar#hva-skal-til-for-at-proxy-klientbiblioteket-for-digital-post-til-innbyggere-skal-fungere)

Eksempel:

```
difi.move.feature.enableDPI=true

difi.move.dpi.mpcId=DigdirSinKø
```

## Neste steg

- [Automatisk oppgradering](automatisk_oppgradering) (anbefalt)
- [Sikkerhetskopi](sikkerhetskopi) (anbefalt)
- [Overvåking](overvaking) (anbefalt)
