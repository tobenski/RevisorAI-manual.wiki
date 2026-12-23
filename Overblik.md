# Overblik: kapacitetsplan, frem til en dato og chefoverblik

Vælg **Overblik** i venstremenuen for at se, om teamet har tid nok til opgaverne de kommende uger. Siden har fanerne **Kapacitetsplan** og **Frem til en dato**, som alle kan se, og fanen **Chefoverblik**, som kun teamledere kan se.

## Kapacitetsplan

Kapacitetsplanen viser fire uger ad gangen. Vælg en anden startdato under **Planperiode fra**, eller brug **Forrige periode** og **Næste periode** under skemaet.

Øverst står fire tal:

- **Arbejdstid**: teamets samlede arbejdstid i perioden efter fravær og lukkedage.
- **Opgavetimer**: den tid, opgaverne forventes at tage.
- **Reserve**: et ekstra tillæg til opgavetimerne, som firmaet har valgt, fx 10 %.
- **Frister i fare**: frister, der ikke kan nås med den tid, der er til rådighed.

### Kapacitet pr. medarbejder

Skemaet har én række pr. medarbejder og én kolonne pr. uge. Tallet i hver boks er **saldoen**: arbejdstid minus opgavetimer og reserve.

| Farve på tal og bjælke | Betydning |
| --- | --- |
| Rød, minus foran | Tidsmangel. Medarbejderen har flere opgaver end tid i ugen. |
| Gul | Højst 10 % af tiden er ledig. |
| Grøn | Der er ledig tid. |

Klik på en boks for at se ugens opgaver og frister for medarbejderen. Står der **Arbejdsuge mangler** under et navn, har medarbejderen ingen arbejdsuge, og firmaet har ingen standarduge. Planen regner med nul timer. Se [Arbejdstid og fravær](https://github.com/tobenski/RevisorAI-manual/wiki/Arbejdstid-og-fravær).

Planen medregner både oprettede opgaver og kommende opgaver fra kundernes aftaler, der endnu ikke er oprettet. De står med **(forventet)** efter navnet. Opgaver, der venter på materiale, er også med. Planen regner med, at materialet kommer i tide, og viser, hvor mange der venter.

### Frister i fare

Listen under skemaet viser kunden, opgaven, den ansvarlige, fristen og hvor mange timer der mangler for at nå den. Vælg en medarbejder i listen for kun at se vedkommendes frister.

### For teamledere

- Ret firmaets **Reserve (%)** øverst, og vælg **Gem reserve**.
- Vælg **Med ekstra timer** i stedet for **Normal arbejdstid** for at se planen med registreret overarbejde.
- Klik på en medarbejders uge, og brug **Afprøv ekstra timer** for at se, om fx 5 ekstra timer løser tidsmanglen. Vælg **Gem scenarie**, hvis det skal med i planen.
- Klik på medarbejderens navn for at rette arbejdstid og fravær.

## Frem til en dato

Vælg fanen **Frem til en dato** for at se, om teamet kan nå opgaverne til og med en bestemt dato, eller hvor mange timers overarbejde der mangler. Alle medarbejdere kan bruge fanen.

1. Vælg datoen under **Til og med**. Datoen tæller med. Skal I være færdige inden en ferie, så vælg den sidste arbejdsdag før ferien.
2. Vælg **Beregn**.

Beregningen tager alle opgaver, der har frist til og med datoen, også overskredne opgaver og kommende opgaver fra kundernes aftaler, før de er oprettet. De står med **(forventet)** efter navnet. Har en opgave både en intern og en officiel frist, bruges den tidligste. Opgaver, der er til godkendelse, er ikke med. Reserven lægges oven i opgavetiden.

Øverst står konklusionen. Den viser, om teamet samlet har timer til overs eller mangler timer, og hvem der ikke selv kan nå sine frister. **Samlet for teamet** er arbejdstiden minus opgavetiden. **Nødvendigt overarbejde** regnes for hver medarbejder for sig, fordi ledig tid hos en kollega ikke automatisk flytter opgaverne. Derfor kan teamet have tid til overs, selv om en medarbejder mangler timer.

Under **Pr. medarbejder** ser du de samme to tal for hver enkelt. Overarbejdet er det mindste antal ekstra timer, der skal til for at holde fristerne undervejs og blive færdig til datoen. Det kan også være nødvendigt hos en medarbejder med tid til overs, hvis en frist ligger, før der er arbejdstid nok. Flyt opgaver til en kollega, eller planlæg overarbejde. Planlagt overarbejde er allerede regnet med.

Lukkedage, helligdage, ferie og fravær er trukket fra arbejdstiden. Under medarbejderens arbejdstid står antallet af arbejdsdage, og om der er registreret ferie eller fravær. Ligger en frist i en lukkeperiode uden arbejdsdage før fristen, står timerne for sig. Flyt fristen, eller lav opgaven på en lukkedag.

En teamleder kan vælge **Planlæg overarbejde** og se et forslag, hvor timerne er fordelt jævnt på arbejdsdagene. Intet gemmes, før du vælger **Gem overarbejde for perioden**.

**Vær opmærksom på** viser, hvad der kan gøre resultatet usikkert: medarbejdere uden arbejdsuge og opgaver, der venter på materiale. Beregningen går ud fra, at materialet kommer i tide. Møder i Outlook er ikke trukket fra, så reserven skal kunne rumme dem.

### Rapporter til planlægningsmødet

Som teamleder henter du to rapporter under konklusionen, når du har beregnet frem til en dato. De åbner i en ny fane. Vælg **Udskriv eller gem som PDF**.

**Planlægningsrapport (PDF)** kan altid tages med til mødet. Den viser timer pr. medarbejder og ikke de enkelte opgaver. Øverst står konklusionen. Kan alle frister nås, viser rapporten hver medarbejders arbejdstid, opgavetid, belastning og tid til overs. Mangler der tid, viser den også, hvad der skal til, for at det går op:

1. **Flyt tid mellem medarbejderne** viser, hvor mange timer der skal flyttes fra hvem til hvem, hvilken måned arbejdet har frist i, og hvornår timerne senest skal flyttes. En kollega får kun tid, når kollegaens egne frister stadig kan nås.
2. **Overarbejde for resten** viser de timer, der er tilbage, når tiden er flyttet, og hvor meget det er ekstra pr. arbejdsdag.
3. **Frister uden arbejdsdage før fristen** viser timer, hvor fristen fx ligger i en lukkeperiode. Forslaget er den tidligste nye frist, der er tid til. Er fristen officiel, skal arbejdet laves på en lukkedag.

Rapporten ændrer ikke noget i RevisorAI. Flyt selv opgaverne, og ret frister og arbejdstid bagefter.

**Overskredne frister og frister i fare (PDF)** viser de enkelte opgaver med kunde, opgavetype, periode, ansvarlig og frister. Først kommer antallet pr. medarbejder, derefter de overskredne frister med den ældste øverst og til sidst fristerne i fare. En frist er overskredet, når den tidligste af intern og officiel frist er passeret, også hvis opgaven kun mangler godkendelse. En frist er i fare, når den ansvarlige ikke har arbejdstid nok inden fristen. Timerne er de samme som under **Frem til en dato**. Kapacitetsplanens **Frister i fare** kan vise andre frister, fordi den lægger overskredne opgaver først i planen.

Listerne er uden Acontoskat, Acontofakturering og Engagementsforespørgsler. Rapporten skriver, hvor mange der er udeladt.

### Angiv tid pr. opgavetype

Som teamleder åbner du **Administration → Opgaver → Tidsforbrug** og skriver, hvor mange timer og minutter en opgave af hver type normalt tager. Vælg **Gem tider**. Tiden bruges med det samme på åbne og kommende opgaver, som står til standardtiden på 30 minutter. Vælg en kunde og **Vis tider**, hvis kunden tager længere eller kortere tid end normalt. Udfyld kun de opgavetyper, der afviger. Et tomt felt bruger opgavetypens tid.

En tid, der er rettet på selve opgaven, går altid forud. Er opgaven oprettet med en anden tid end 30 minutter, bruges den, medmindre kunden har fået sin egen tid. Acontofakturering er altid 10 minutter.

### Resterende tid følger arbejdstrinene

Når du krydser arbejdstrin af, falder opgavens resterende tid. Hvert trin har en vægt. Er **Moms afstemt** fx udført på en momsopgave, er det meste af tiden brugt. Et trin sat til **Ikke relevant** får sin andel fordelt på de øvrige trin.

Teamledere kan ændre, hvor meget hvert trin fylder. Åbn **Administration → Opgaver → Tidsforbrug**, og vælg **Ret fordeling** ud for opgavetypen. Fordelingen gælder så for alle kunder. Vælg først en kunde og **Vis tider**, hvis den kun skal gælde for den kunde. Angiv hele procenter, som giver 100 tilsammen, og vælg **Gem fordeling**. **Brug standardfordelingen** fjerner ændringen igen. Retter du **Resterende minutter** under **Arbejdstrin → Status, ventetid og resttid**, gælder dit tal, indtil du retter det igen. Tøm feltet og gem for at lade RevisorAI beregne tiden igen.

## Chefoverblik

**Chefoverblik** samler alle firmaets aktive opgaver **Pr. medarbejder** og **Pr. opgavetype** og viser de **Nærmeste frister**.

Under **Hent overblik** kan du hente lister som Excel-fil eller udskrive dem, fx **Alle aktive opgaver**, **Til godkendelse** eller **Afsluttet i år**.

Ved **Alle aktive opgaver** vælger du først en **Periode**: frist inden 30, 60, 90 eller 180 dage eller **Alle frister**. Antallet af opgaver står ved hvert valg, og 60 dage er valgt på forhånd. Overskredne opgaver og opgaver uden frist er altid med. Listen skriver, hvor mange opgaver med senere frist der ikke er med.

**Afventer materiale** viser opgaver, hvor perioden er slut, og materialet ikke er modtaget, ligesom **Rykkerliste** på Kontoroverblik. Den ældste står øverst. Antallet af opgaver står ved hver liste.

- **Udskriv / PDF** åbner listen i en ny fane. Vælg **Udskriv eller gem som PDF**. **Alle aktive opgaver** begynder med et resumé med sumlinjen **I alt**, og derefter følger hver medarbejders opgaver på en ny side.
- **Excel** henter de samme opgaver. Brug filterknapperne i overskriften til at sortere og filtrere. **Alle aktive opgaver** har også et resumé og en fane pr. medarbejder.

PDF og Excel er uden **Acontoskat**, **Acontofakturering** og **Engagementsforespørgsler**, så listerne ikke bliver for lange. Tallene i resuméet kan derfor være lavere end i Chefoverblik, som viser alle opgaver.

Opgaver med overskredet frist er røde, og opgaver med frist inden for 7 dage er gule.

[Brugermanualens startside](https://github.com/tobenski/RevisorAI-manual/wiki)
