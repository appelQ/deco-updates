# DECO – versionsuppgifter

Offentlig versionskälla för DECO. Standardklienten läser `latest-v2.json` (schema 2), med pakettyp, version, SHA-256 och en vanlig installationslänk till SharePoint. `latest.json` (schema 1) är en separat legacy-feed för äldre klienter och ändras inte genom v2-publicering.

| Kanal | Användning | Senast publicerat i v2 |
| --- | --- | --- |
| Alpha | Eget test och felsökning | 0.30.15-alpha.1 · ZIP |
| Beta | Godkänt teamtest | Ingen |
| Stable | Godkänd ordinarie användning | Ingen |

En kanal utan publicerad version anges som `null`. Alpha-posten avser det redan byggda paketet 0.30.15-alpha.1 med samlad batch 1–2. Senare opaketerade diagnostik- och Docs-rättningar på källgrenen ingår inte i ZIP-filen. Legacy-feeden behåller den äldre testversionen 0.30.6-alpha.1.

Installationspaketen kräver befintlig SharePoint-behörighet och hämtas efter vanlig inloggning. Versionsfilen ger ingen åtkomst. Den innehåller en vanlig filadress utan delningsparametrar.

SHA-256 är beräknad från originalpaketet. Den nedladdade SharePoint-filens hash har jämförts med originalet och bekräftats av projektägaren. Hashen är inte en digital signatur.

Publicera paketet först och versionsposten därefter. Versionsnamn, manifest och paketlänk ska matcha. Ersätt inte paketets innehåll under ett redan publicerat versionsnamn.

Detta repo innehåller endast README och versionsmetadata. Källkod, installationspaket, kundkontakter, ärendedata och autentiseringsuppgifter hanteras separat.
