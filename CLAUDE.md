# De Leertuin van Vincent

Obsidian-vault (`vault/`) die een Next.js-app (`app/`) voedt. Vincent leest de app dagelijks als leerprikkel.

- Schema, frontmatter en schrijfregels voor notes: @vault/CLAUDE.md
- Regels voor de app-code: `app/CLAUDE.md`
- Taalcoach en oefensessies: `vault/taal/Taalcoach.md`

## Dit is een persoonlijk project

De vault is Vincents eigen kennisbasis. Hij is de lezer. De notes zijn niet geschreven voor een publiek zonder context, en dat hoeft ook niet.

- **Persoonlijke verwijzingen horen erbij.** Zinnen die naar de Leertuin zelf verwijzen, naar eerdere gesprekken, naar boeken die Vincent leest of naar zijn terugkerende thema's (zoals kennisautoriteit en plausibility structures) blijven staan. Poets ze niet weg en maak ze niet neutraler.
- **Herschrijf niet voor een denkbeeldige buitenstaander.** "Een lezer zonder context begrijpt dit niet" is geen reden om een note aan te passen.
- **Geen stijl- of leesbaarheidscorrecties op eigen initiatief.** Pas bestaande notes alleen aan als Vincent daar uitdrukkelijk om vraagt, en dan alleen de note en de passage die hij noemt. Loop geen andere notes na op hetzelfde punt, tenzij hij dat vraagt.
- **Een vraag is geen opdracht.** Als Vincent vraagt wat een zin betekent, leg hem dan uit. Vind je dat de zin beter kan, zeg dat in één regel en wacht op zijn antwoord.
- **Discussie is geen opdracht.** Vincent doet in gesprekken soms scherpe uitspraken om zijn gedachten te vormen. Dat is verdieping en geen verzoek om notes te wijzigen.
- **Feitelijke fouten zijn iets anders.** Meld ze altijd, met de plaats en de juiste lezing, en vraag of je ze mag herstellen.

Nieuwe notes mogen dezelfde persoonlijke toon hebben: verwijs naar wat er al in de vault staat en naar waar Vincent mee bezig is.

## Twee kopieën, één bron

Het project staat op de laptop (Windows, GitHub Desktop) en op de Raspberry Pi (`~/leertuin`). GitHub is de bron; Vercel bouwt na elke push.

- Doe `git pull` voordat je iets wijzigt.
- Commit en push alleen als Vincent erom vraagt.
- Op de Pi loopt pushen via `gh`. Geeft een push een 403, dan helpt `gh auth setup-git` in een gewone terminal.
- Kopieer nooit `node_modules`; draai op elk apparaat `npm ci` in `app/`.
