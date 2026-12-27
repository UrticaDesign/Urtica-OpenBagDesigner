# Bidra til Urtica OpenBagDesigner

Takk for interessen! Saker, ideer og pull requests er velkomne.

## Rapportere en feil

Bruk [feilrapport-malen](https://github.com/UrticaDesign/Urtica-OpenBagDesigner/issues/new?template=feilrapport.md) (eller opprett en vanlig sak). Oppgi alltid:

- hvilken nettleser og enhet du bruker (f.eks. Firefox på Windows, Safari på iPad)
- versjonsnummeret (står øverst i appen)
- hva du gjorde, hva som skjedde, og hva du ventet

Feilrapporter ses gjennom månedlig.

## Foreslå en endring eller ny funksjon

Opprett en sak med «Funksjonsforslag», og beskriv hva du vil lage og hvorfor det passer appen. Diskusjonen kan kortes ned mye når vi er enige om retningen før du skriver kode.

## Bidra med kode

1. Lag en forgrening (fork) av repoet, og en egen gren til endringen din.
2. Hold deg til appens prinsipper:
   - **én enkelt HTML-fil** – ingen eksterne biblioteker, ingen byggetrinn, ingen nettadresser
   - **100 % offline** – ingen nettverkskall, ingen sporing
   - **norsk og enkelt språk** i grensesnittet, forståelig også for nybegynnere
   - bærekraft: mindre papirbruk og mindre stoffsvinn der det kan velges
3. Send en pull request med en kort beskrivelse av hva endringen gjør.

## Eierskap og godkjenning

Urtica Design (prosjekteieren) godkjenner alle endringer før de tas inn. Pull requests uten tilhørende forklaring eller som bryter prinsippene over, kan avvises med en begrunnelse.

## Oversettelser

Appen finnes på norsk, dansk, svensk, tysk og engelsk. Norsk er utgangspunktet.

- Alle oversettelsene ligger i ordlisten `ORD` i `index.html`: `"norsk tekst": ["dansk", "svensk", "tysk", "engelsk"]`. Vil du rette en oversettelse, endrer du teksten der.
- Ny tekst i koden skrives på norsk inne i `tt('…')`. Verdier settes inn med `{}`: `tt('Last ned ark {}', merke)`. Legg så teksten til i `ORD`. Teksten som står fast i HTML-delen, trenger bare å stå i `ORD`.
- Oversettelsen må ha like mange `{}` som den norske teksten. Må rekkefølgen være en annen, bruker du `{1}` og `{2}`.
- Mangler en oversettelse, vises den norske teksten.

Rettelser fra folk som syr og har språket som morsmål, er særlig velkomne. Opprett gjerne en sak hvis du ikke vil endre koden selv.
