# Tilslut firmaets Microsoft 365 til RevisorAI

Brug denne vejledning, når du har modtaget opsætningsmailen fra firmaets tilmeldingsansvarlige. Tilslutningen består af en godkendelse i Microsoft Entra og, hvis firmaet skal have et dokumentarkiv, en opsætning i SharePoint. Én administrator kan gennemføre begge trin. Hvis ansvaret er fordelt, godkender én person forbindelsen, og en kollega i samme Microsoft 365-organisation færdiggør arkivet.

## 1. Godkend forbindelsen på firmaets vegne

Åbn **Åbn opsætningen** i mailen. Kontrollér firmaadressen og arbejdsmailen på den person, der skal være første firmaadministrator i RevisorAI. Gå videre til Microsoft med en konto, der må give samtykke til de ønskede Microsoft Graph-programtilladelser for organisationen. Rollen **Privileged Role Administrator** er et eksempel. Kontrollér organisation, app og tilladelser, inden du godkender. Ved login bruger RevisorAI `openid` og `profile` til at identificere konto og organisation.

| Programtilladelse | Omfang og anvendelse |
| --- | --- |
| `User.Read.All` | Giver læseadgang til organisationens brugerprofiler. RevisorAI bruger den til at finde og kontrollere de medarbejderkonti, firmaet tilknytter. |
| `Sites.Selected` | Giver adgang til særskilt tildelte SharePoint-websteder. På firmaets arkiv får RevisorAI fuld kontrol til at håndtere bilag, biblioteker, mapper og medarbejderadgang. |
| `Calendars.ReadBasic.All` | Giver adgang til grundlæggende kalenderoplysninger (tidspunkt, emne og optagetstatus, ikke aftalernes indhold) i organisationens postkasser. RevisorAI læser kun kalenderen hos de medarbejdere, der selv tilvælger den. |

Har firmaet godkendt RevisorAI, før kalendertilladelsen kom med, viser kalendersiden »Kalenderen kunne ikke læses«. Firmaets Microsoft 365-administrator åbner da **Entra admin center → Enterprise applications → RevisorAI – firmatilslutning → Permissions** og vælger **Grant admin consent** for organisationen.

Programtilladelserne kan bruges, uden at en administrator er logget ind. Hvis tilmeldingen omfatter et arkiv, fortsætter du til trin 2. Ved tilmelding uden arkiv afsluttes opsætningen efter godkendelsen.

## 2. Tilslut SharePoint-arkivet eller overdrag opgaven

Fortsæt selv, hvis din konto har de nødvendige SharePoint-rettigheder. Ellers overdrager du arkivopsætningen til firmaets SharePoint-administrator efter første trin. Kollegaen logger ind med sin egen konto i samme organisation og fortsætter med det arkiv, der hører til den godkendte firmaadresse.

Den person, der tildeler adgang, skal være **SharePoint Administrator** eller højere og medlem af det nye arkivwebsted. Den udpegede firmaadministrator i RevisorAI kan være en anden person.

Arkivwebstedet oprettes med firmaets udpegede administrator i RevisorAI som ejer. Er det en anden person end den, der laver SharePoint-trinnet, stopper det sidste trin med **HTTP 403**. Gør så sådan:

1. Åbn **SharePoint Admin Center → Websteder → Aktive websteder** og søg på **RevisorAI**.
2. Vælg webstedet → **Medlemskab** → **Webstedsadministratorer** → **Tilføj webstedsadministratorer**, tilføj dig selv, og gem.
3. Vent et par minutter, og vælg **Fortsæt opsætningen** i RevisorAI. Har du lukket fanen, åbner du opsætningsmailen igen.

| Delegeret tilladelse | Hvad bruger opsætningsappen den til? |
| --- | --- |
| SharePoint · `AllSites.FullControl` | Opretter firmaets arkivwebsted og kontrollerer, at det er klar. |
| Microsoft Graph · `Sites.FullControl.All` | Finder firmaets SharePoint-adresse og tildeler RevisorAI adgang til det nye arkiv. |

Opsætningsappen handler på den indloggede administrators vegne. Disse to tilladelser kan give fuld kontrol på tværs af de SharePoint-websteder, kontoen har adgang til. Driftsappens adgang via `Sites.Selected` kræver en særskilt tildeling på det enkelte websted.

## Når tilslutningen er gennemført

Den udpegede firmaadministrator modtager et loginlink til arbejdsområdet. Hvis navnet på organisationen, firmaadressen eller de viste tilladelser afviger fra bestillingen, kan du kontakte support@revisorai.dk før godkendelsen. Oplys firmaadressen og den viste besked. Dit personlige opsætningslink skal blive i mailen.

## Hvis SharePoint-arkivet melder fejl eller en medarbejder venter på adgang

Log ind som **firmaadministrator i RevisorAI**. Åbn derefter `/admin/arkiv` på firmaets egen adresse. Er firmaadressen fx `eksempelhus.revisorai.dk`, er arkivsiden `https://eksempelhus.revisorai.dk/admin/arkiv`.

- **Oprettelsen er mislykket.** Læs statusbeskeden. Hvis den nævner manglende Microsoft-tilladelser, kan firmaets Microsoft 365-administrator godkende dem via **Godkend Microsoft-tilladelser til arkivet**. Vælg derefter **Prøv oprettelsen igen** på arkivsiden.
- **Oprettelsen er stadig i gang.** Vælg **Kontrollér igen** for at få en ny status. Når arkivet er klart, kan du åbne firmaets fælles arbejdsmappe via **SharePoint** i venstremenuen.
- **En medarbejder venter på at få eller miste adgang.** På arkivsiden viser **Afventende personlige adgangsændringer** antallet af ændringer, som RevisorAI endnu ikke har gennemført. Vælg **Kontrollér igen**. Når tallet er nul, er køen tom. Ved fratagelse af adgang skal firmaet også kontrollere eventuel adgang via særskilte delinger eller SharePoint-grupper.

Hvis fejlen gentager sig, eller en adgangsændring bliver ved med at stå i kø, så skriv til support@revisorai.dk med firmaadressen, tidspunktet og statusbeskeden. Udelad personlige opsætningslinks og kundeoplysninger.

[Tilbage til firmatilmeldingen](https://github.com/tobenski/RevisorAI-manual/wiki/Firmatilmelding) · [Microsoft om administratorsamtykke](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/grant-admin-consent) · [Microsoft om adgang til et SharePoint-websted](https://learn.microsoft.com/en-us/graph/api/site-post-permissions)

[Brugermanualens startside](https://github.com/tobenski/RevisorAI-manual/wiki)
