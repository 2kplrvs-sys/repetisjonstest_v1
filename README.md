# Repetisjonstest – Vg2 kjemiprosess- og laboratoriefag

En test for én elev om gangen, med flervalgsspørsmål. Den bruker de samme spørsmålene og regneoppgavene som Fagduell.

## Innhold
- `index.html` – hele testen i én fil. Den trenger ingen installasjon eller server.

## Publisere med GitHub Pages
1. Last opp `index.html` og `README.md` til et repository, for eksempel `repetisjon`. Du kan også legge filene i en undermappe `repetisjon/` i samme repository som fagduellen.
2. Gå til **Settings → Pages**, velg **Deploy from a branch**, så `main` og `/ (root)`, og trykk **Save**.
3. Etter et par minutter ligger testen på `https://<brukernavn>.github.io/repetisjon/`. Ligger den i en undermappe hos fagduellen, blir adressen `.../fagduell/repetisjon/`.

## Slik virker den
- Eleven skriver navnet sitt og velger tema, antall spørsmål (10/20/30) og modus.
- **Øving:** eleven ser riktig svar og forklaring etter hvert spørsmål.
- **Test:** eleven ser resultatet først når testen er ferdig.
- Resultatsiden viser prosent, poeng per tema og alle feil med riktig svar og forklaring.
- **Øv på feilene:** eleven får bare de spørsmålene hen svarte feil på.
- **Kopier resultat til læreren:** kopierer en kort rapport med navn, dato, poeng per tema og feil. Eleven kan lime den inn i Teams, e-post eller en innlevering.
- De siste resultatene lagres i elevens egen nettleser (localStorage). Ingenting sendes til noen server.
- Tastatur: 1–4 for å svare, Enter for neste.

## Legge til faste spørsmål
Søk etter `const B=[` i `index.html`. Hvert spørsmål er en linje:

```js
['tema','Spørsmål','Riktig svar','Feil 1','Feil 2','Feil 3','Valgfri forklaring'],
```

Gyldige tema: `beregning`, `ph`, `enheter`, `balanse`, `pid`, `hms`, `lab`, `prosess`, `industri`.
Regneoppgavene som lages på nytt hver gang, ligger i `const G={`.

Hvis du også bruker Fagduell, kan du kopiere de samme endringene dit, slik at begge har samme spørsmålsbank.
