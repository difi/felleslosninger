---
title: Sjekkliste for Ansattporten Integrasjon
description: Krav og anbefalinger for integrasjon mot Ansattporten

sidebar: ansattporten
product: Ansattporten
---

# Sjekkliste for Ansattporten Integrasjon

Kortfattet sjekkliste for integrasjon mot Ansattporten. For detaljer, se [Hva er Ansattporten?](ansattporten_om) og [integrasjonsguiden](ansattporten_guide).

> 🔒 = sikkerheitsrelatert punkt. **Krav** = må oppfyllast. **Anbefalt** = bør oppfyllast.

## Før oppstart

- [ ] Akseptere Digdir sine [bruksvilkår](https://samarbeid.digdir.no) for fellesløsninger
- [ ] [Registrere integrasjon](ansattporten_om#hvordan-administrerer-jeg-ansattporten-) med `integration_type` satt til **`ansattporten`** (ikkje `idporten`)
- [ ] Registrere `redirect_uris`, `post_logout_redirect_uris` — `localhost` er berre tillate i test (bruk `127.0.0.1`/`[::1]`)
- [ ] Velge [bruksscenario](ansattporten_om#hvilke-bruksscenarioer-støttes): vanlig innlogging, på vegne av virksomhet, eller datadeling

## Autentisering og token

- [ ] 🔒 **Krav:** Bruke [PKCE]({{site.baseurl}}/docs/idporten/oidc/oidc_func_pkce.html) med `code_challenge_method=S256` — beskyttar mot autorisasjonskode-avlytting
- [ ] Inkludere påkrevde parametere: `client_id`, `redirect_uri`, `scope` (min. `openid`), `response_type=code`
- [ ] 🔒 **Krav:** Bruke `state` og `nonce` for CSRF- og replay-beskyttelse
- [ ] 🔒 **Krav:** Velge riktig sikkerheitsnivå/eID med `acr_values` (sjå [protokoll](ansattporten_protocol)) basert på risikovurdering
- [ ] 🔒 **Anbefalt:** Vurdere [PAR]({{site.baseurl}}/docs/idporten/oidc/oidc_protocol_par.html) for tenester med høge sikkerheitskrav
- [ ] 🔒 **Krav:** Implementere [klientautentisering]({{site.baseurl}}/docs/idporten/oidc/oidc_protocol_token.html) (`client_secret_basic`, `client_secret_post`, eller `private_key_jwt`)
- [ ] 🔒 **Krav:** Sende `code_verifier` i token-forespørselen — fullfører PKCE-flyten
- [ ] 🔒 **Krav:** [Validere ID-token]({{site.baseurl}}/docs/idporten/oidc/oidc_protocol_id_token.html): signatur, `aud`, `exp`, `iat`, `nonce`, og at `acr` matcher forespurt nivå
- [ ] 🔒 **Krav:** Validere at `iss` i ID-token stemmer med **Ansattporten** (ikkje ID-porten) — feil issuer kan bety at tokenet ikkje er til deg
- [ ] Respektere token-levetider og bruke refresh_token for fornyelse
- [ ] 🔒 **Anbefalt:** Bruke [well-known endepunkt](ansattporten_wellknown) for dynamisk konfigurasjon og JWK-henting — sikrar kontinuerleg drift ved sertifikatbytte

## Representasjon og organisasjonsvelger (valgfritt)

Ansattporten støttar to [autoritative kjelder](ansattporten_om#autoritative-kilder-for-representasjon) for representasjon. Vel den som passar ditt bruksscenario:

### Via Altinn Autorisasjon (RAR-type `ansattporten:altinn:resource`)

- [ ] Krever at du er [tjenesteeier i Altinn](ansattporten_om#hvem-kan-bruke-ansattporten-)
- [ ] Brukar personleg eID (BankID o.l.) — gjev sikkerheitsnivå `substantial` eller `high`
- [ ] Tilgang styrast per Altinn-ressurs med handlingar (`read`, `write` osv.) via roller, tilgangspakkar eller direkte delegering
- [ ] Oppgje `resource` (Altinn-ressurs URN) i RAR-forespørselen

### Via Virksomhetsbroen (RAR-type `ansattporten:orgno`)

- [ ] Brukar jobbkonto (Microsoft Entra ID) — gjev sikkerheitsnivå `entraid` (lågare tryggleik enn personleg eID)
- [ ] Arbeidsgjevar styrer tilgang via filterreglar basert på e-postadresse, domene eller Entra ID-gruppe
- [ ] Krev at nokon med Altinn-rolla "Administrere organisasjonstilknytning i Ansattporten" set opp reglane
- [ ] 🔒 **Merk:** Lågare sikkerheitsnivå enn Altinn — eignar seg når høg identitetstryggleik ikkje er påkrevd
- [ ] **Merk:** Framleis i pilot og berre tilgjengeleg i test — send `acr_values=entraid`, sjå [Entra ID](ansattporten_entraid) og [Virksomhetsbroen](ansattporten_virksomhetsbroen)

### Felles for begge

- [ ] Følg [guide for representasjon](ansattporten_representasjon) — bruker RAR (`authorization_details`)
- [ ] 🔒 Forstå at Ansattporten kun formidlar representasjon — **den utfører ikkje tilgangskontroll** for tenesta di. Tenesta må sjølv avgjere om brukaren har tilgang

## Sesjonshandtering

- [ ] Forstå at det **ikkje er SSO** mellom tenester i Ansattporten — [isolert sesjon](ansattporten_om#ingen-sso-funksjonalitet-mellom-tjenester) er tvangssatt
- [ ] 🔒 **Krav:** Implementere utlogging via /endsession-endepunktet
- [ ] 🔒 **Krav:** Sette lokal sesjon til maks 30 minutter inaktivitet (maks 120 min total)
- [ ] 🔒 **Krav:** Sende brukar til Ansattporten med ny autentiseringsforespørsel ved lokal timeout
- [ ] 🔒 **Anbefalt:** Bruk `prompt=login` for [tvungen re-autentisering]({{site.baseurl}}/docs/idporten/oidc/oidc_guide_idporten.html#tvungen-re-autentisering) ved sikkerheitskritiske operasjonar

## Tryggleik og nøkkelhandtering

- [ ] 🔒 **Krav:** Etabler sikker nøkkelhandtering — beskytt private nøklar (client_secret, asymmetriske nøklar, virksomheitssertifikat). Definer prosedyrar for oppbevaring, backup, tilgangsstyring, fornyelse og kompromitteringshandtering
- [ ] 🔒 **Krav:** Gjennomfør risikovurdering — bruk til å velje sikkerheitsnivå og autentiseringsmetode
- [ ] 🔒 **Krav:** Åpne utgåande brannmur for [Ansattporten sine IP-adresser]({{site.baseurl}}/docs/general/IP.html) (om aktuelt)
- [ ] 🔒 **Anbefalt:** Bruk HSM for nøkkeloppbevaring
- [ ] 🔒 **Anbefalt:** Bruk [virksomhetssertifikat]({{site.baseurl}}/docs/idporten/idporten/idporten_overordnet.html#bruk-av-virksomhetssertifikat) for klientautentisering og automatisert nøkkelrotasjon

## Logging

- [ ] 🔒 **Krav:** Logg autentiseringsforsøk: tidspunkt, handling, resultat, IP-adresse, `sid`, valgt organisasjon
- [ ] 🔒 **Krav:** Vurder personvern i logging (fødselsnummer vs. behov)
- [ ] 🔒 **Anbefalt:** Følg [anbefalingar for sertifikatbehandling, logging og sporing](https://www.digdir.no/datadeling/sertifikatbehandling-logging-og-sporing/2438)

## Testing

- [ ] Test i riktig miljø — well-known: [test](https://test.ansattporten.no/.well-known/openid-configuration) / [prod](https://ansattporten.no/.well-known/openid-configuration)

## Spesielle bruksområder

- [ ] **Mobilapper**: Følg [integrasjonsguide for app]({{site.baseurl}}/docs/idporten/oidc/oidc_auth_app.html)
- [ ] **SPA/JavaScript**: Følg [integrasjonsguide for SPA]({{site.baseurl}}/docs/idporten/oidc/oidc_auth_spa.html)
- [ ] **API-sikring/datadeling**: Følg [Ansattporten datadeling](ansattporten_datadeling)

## Tilleggsfunksjonalitet (valgfritt)

- [ ] Hente brukerinfo frå [userinfo-endepunktet]({{site.baseurl}}/docs/idporten/oidc/oidc_protocol_userinfo.html)

## Kostnader

- [ ] Kjenn til at Ansattporten deler [200.000-innloggingskvoten](ansattporten_om#hva-koster-ansattporten-) med ID-porten

## Ved problemer

Kontakt servicedesk@digdir.no — oppgi client_id, miljø og beskrivelse.

## Ressurser

- [Hva er Ansattporten?](ansattporten_om)
- [Integrasjonsguide (vanlig innlogging)](ansattporten_guide)
- [Representasjon i Ansattporten](ansattporten_representasjon)
- [RAR-typar](ansattporten_rar)
- [Well-known endepunkt](ansattporten_wellknown)
- [PKCE]({{site.baseurl}}/docs/idporten/oidc/oidc_func_pkce.html)
- [PAR]({{site.baseurl}}/docs/idporten/oidc/oidc_protocol_par.html)
- [ID-token dokumentasjon]({{site.baseurl}}/docs/idporten/oidc/oidc_protocol_id_token.html)
- [Token-endepunkt]({{site.baseurl}}/docs/idporten/oidc/oidc_protocol_token.html)
- [Autorisasjonsendepunkt]({{site.baseurl}}/docs/idporten/oidc/oidc_protocol_authorize.html)
- [Protokoll i Ansattporten](ansattporten_protocol)
- [OpenID Connect Core 1.0 spesifikasjon](https://openid.net/specs/openid-connect-core-1_0.html)
- [Veileder for virksomhetsautentisering](https://www.digdir.no/datadeling/sertifikatbehandling-logging-og-sporing/2438)
- [Samarbeidsportalen](https://samarbeid.digdir.no/ansattporten/ansattporten-er-no-i-produksjon-som-ei-fullverdig-fellesloysing/2969)
