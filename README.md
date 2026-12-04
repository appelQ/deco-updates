# DECO – versionsuppgifter

Offentlig versionskälla för DECO. `latest.json` anger senast publicerade version per kanal och länkar till rätt installationspaket i SharePoint.

| Kanal | Användning |
|---|---|
| Alpha | Eget test och felsökning |
| Beta | Godkänt teamtest |
| Stable | Godkänd ordinarie användning |

En kanal utan publicerad version anges som `null`. Den första posten är den tidigare testversionen `0.30.6-alpha.1`; senare inloggningsrättningar ingår inte i det paketet.

Installationspaketen kräver befintlig SharePoint-behörighet och hämtas efter vanlig inloggning. Versionsfilen ger ingen åtkomst. Den innehåller en vanlig filadress utan delningsparametrar.

SHA-256 är beräknad från originalpaketet. Den kan användas för att jämföra den hämtade ZIP-filen; den är inte en digital signatur.

Publicera paketet först och versionsposten därefter. Versionsnamn, manifest och paketlänk ska matcha. Ersätt inte paketets innehåll under ett redan publicerat versionsnamn.

Detta repo innehåller endast README och versionsmetadata. Källkod, installationspaket, kundkontakter, ärendedata och autentiseringsuppgifter hanteras separat.
