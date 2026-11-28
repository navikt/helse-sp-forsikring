# sp-forsikring

Vurderer hvilken forsikring en person har for sykepenger, til bruk for å regne ut tilleggssykepenger (folketrygdloven § 8-36 og § 8-39). Vurderingen bygger på rettighetskategorien og individuelle forsikringer registrert i Infotrygd. Spleis spør bare om selvstendig næringsdrivende.

## Hva appen gjør

- Svarer på behovet `Forsikringsvurdering` fra Spleis. Appen lagrer vurderingen og svarer med id-en. Finnes det allerede en vurdering for samme rettighetskategori og skjæringstidspunkt, gjenbruker appen den.
- Svarer på behovet `ForsikringsvurderingResultat` med hva vurderingen gir, blant annet om personen har forsikring og hvilken dekning forsikringen gir.
- Lar saksbehandleren i Speil sjekke en vurdering på nytt mot Infotrygd. Har utfallet endret seg, lagrer appen en ny vurdering og forteller Spleis om det.
- Oppretter oppgaver i Gosys når en selvstendig næringsdrivende med forsikring trenger oppfølging, for eksempel når retten til sykepenger opphører, eller når sykepengegrunnlaget avviker mye fra premiegrunnlaget for forsikringen.
- Lagrer hvor mye som er utbetalt per forsikringstype, til statistikk.

## Integrasjoner

- **Mottar** behov fra Spleis på rapiden, og hendelsene `vedtak_fattet`, `selvstendig_utbetalt_etter_ventetid` og `selvstendig_ingen_dager_igjen`.
- **Henter** rettighetskategorien fra [sp-rettighetskategori](https://github.com/navikt/helse-sp-rettighetskategori), og alle individuelle forsikringer personen har hatt fra en replika av Infotrygd-databasen.
- **Sender** løsninger, `endret_forsikringsvurdering` og subsumsjoner på rapiden. Oppgaver opprettes i Oppgave (Gosys).
- **Svarer** på HTTP-kall:
  - Spesialist, spre-gosys og Sporbar henter vurderinger med maskin-til-maskin-token.
  - Speil ber om ny sjekk mot Infotrygd på vegne av saksbehandleren.
  - [sp-forsikring-statistikk](https://github.com/navikt/helse-sp-forsikring-statistikk) henter utbetalte summer per forsikringstype.
  - `flex-sykmeldinger-backend` (team Flex) har tilgang til et endepunkt som vurderer forsikring uten å lagre noe.

## Moduler

- `sp-forsikring`: selve appen.
- `migreringer`: Flyway-migreringer for databasen.
- `opprydding-dev`: sletter persondata i dev når det kommer `slett_person` på rapiden.

## Typer for individuelle forsikringer i Infotrygd
Det er fem forskjellige typer forsikringer denne appen finner svar om fra Infotrygd. De ligger som type 1 til 5 i dataen fra Infotrygd.
Hva de tallene betyr vises i dette skjermbildet:

![Skjermbilde av Infotrygd med forsikringstyper](forsikringstyper.png)

- Type 1: 80 % dekningsgrad fra dag 1.
- Type 2: 100 % dekningsgrad fra dag 17.
- Type 3: 100 % dekningsgrad fra dag 1.
- Type 4: 100 % dekningsgrad fra dag 1, spesifikt for jordbrukere. Disse har allerede kollektiv forsikring som gir de 100 % dekningsgrad fra dag 17, så dette er en ekstra forsikring som gir de 100 % dekningsgrad fra dag 1.
- Type 5: 100 % dekningsgrad fra dag 1, spesifikt for frilansere.

Tallene under hver type viser prosent av premiegrunnlaget forsikringen koster i 2025. Disse oppdateres hvert år, så de endres.

## Henvendelser

Spørsmål knyttet til koden eller prosjektet kan stilles som issues her på GitHub.

### For NAV-ansatte

Interne henvendelser kan sendes via Slack i
kanalen [#sykepenger-værsågod](https://nav-it.slack.com/archives/C019637N90X).

## Kode generert av GitHub Copilot

Dette repoet bruker GitHub Copilot til å generere kode.
