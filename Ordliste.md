# Ordliste

Her er de ord, der går igen i RevisorAI og i vejledningerne, forklaret kort.

## Opgaver og perioder

| Ord | Betydning |
| --- | --- |
| **Opgavetype** | Hvilken slags arbejde opgaven er, fx Moms, Bogføring eller Årsregnskab for selskab. Hver opgavetype har sine egne arbejdstrin og sin egen [vejledning](https://github.com/tobenski/RevisorAI-manual/wiki#opgavetyper). |
| **Periode** | Det tidsrum, en opgave dækker, fx 3. kvartal for moms eller regnskabsåret 2026 for et årsregnskab. Hver periode er sin egen opgave. |
| **Serie** og **forekomst** | En opgave, der gentages, fx kvartalsmoms, er en serie. Hver gentagelse kaldes en forekomst eller en periode. |
| **Opgaveaftaler** | Kundens faste aftaler under **Stamdata** på kundekortet, fx momsperiode, løbende bogføring og årsregnskab. RevisorAI opretter opgaverne ud fra dem. |
| **Manuelt oprettet opgave** | En opgave, du selv har oprettet under **Opgaver → Opret opgave** i stedet for via kundens aftale. |
| **Tidligste start** | Den første dag, hvor det giver mening at gå i gang, fx dagen efter periodens slutning. |
| **Intern frist** | Firmaets egen frist for at blive færdig. Den kan rettes. |
| **Officiel frist** | Myndighedens frist, fx Skattestyrelsens momsfrist eller Erhvervsstyrelsens frist for årsrapporten. |
| **Forventet tidsforbrug** | Hvor lang tid opgaven forventes at tage. Bruges i dagsplanen og kapacitetsplanen. |
| **Resttid** | Hvor meget tid der er tilbage på en opgave, der er i gang. |

## Opgavepanelet

| Ord | Betydning |
| --- | --- |
| **Opgavepanelet** | Vinduet, der åbner, når du klikker på en opgave. Det har fanerne **Stamdata**, **Arbejdstrin** og **Historik**, og på nogle opgavetyper også **Noter**. |
| **Stamdata** | De faste oplysninger om opgaven: kunde, ansvarlig, periode, frister og tidsforbrug. Kundekortet har også en fane, der hedder Stamdata. |
| **Arbejdstrin** | Opgavens tjekliste, fx *Materiale modtaget*, *Afstemt* og *Faktureret*. Du markerer hvert trin, når det er gjort. |
| **Trinoversigt** | Trinene vist direkte i opgavelisten, så du kan markere et trin uden at åbne opgaven. Et klik på trinnets knap gemmer dags dato. |
| **Næste skridt** | Knappen i opgavelisten, der markerer det næste trin, der mangler. |
| **Ikke relevant** | Fravælger et trin, der ikke skal laves for kunden. Fravalget gælder også de kommende perioder, indtil du vælger **Gør relevant igen**. |
| **Supplerende trin** | Ekstra trin, som er lagt på netop denne kunde. De står før **Faktureret**. |
| **Note for denne periode** | En note, der kun står på denne periode. |
| **Fast note til kommende perioder** | En note, der følger med til de næste perioder af samme opgave. |
| **Arbejdsside** | En side med plads til mere dokumentation, fx afstemninger, arbejdspapirer og godkendelser. Den åbnes fra opgavens **Stamdata** eller fra **Min dag**. Det er frivilligt at bruge den. |
| **Historik** | Hvem der har ændret eller registreret hvad og hvornår. Opgaven og kundekortet har hver deres historik. |

## Status

| Status | Betydning |
| --- | --- |
| **Ikke startet** | Der er ikke registreret arbejde endnu. |
| **I gang** | Mindst ét trin er udført, eller opgaven er startet. |
| **Klar til lukning** | Alle trin er udført eller fravalgt. Vælg **Luk opgave** for at afslutte. Bruges fx ved årsopgaver og skatteopgaver. |
| **Til godkendelse** | Opgaven venter på, at en kollega godkender den. |
| **Afsluttet** | Opgaven er færdig og findes under kundens **Historik → Afsluttede opgaver**. |

## Kunder

| Ord | Betydning |
| --- | --- |
| **Kundekort** | Siden for én kunde, med fanerne **Stamdata**, **Aktive opgaver**, **Kundeopstart**, **Historik** og **Ophør**. Se [Kundekort](https://github.com/tobenski/RevisorAI-manual/wiki/Kundekort). |
| **Kundeansvarlig** | Den medarbejder, der har ansvaret for kunden. Der skal være valgt en aktiv kundeansvarlig, før RevisorAI kan oprette opgaver ud fra kundens aftaler. |
| **Opgaveansvarlig** | Den medarbejder, der har ansvaret for den enkelte opgave. |
| **Fast medarbejder** | Den medarbejder, der normalt laver arbejdet for kunden. Foreslås først, når en opgave skal overdrages. |
| **Kundeopstart** | Tjeklisten over det, firmaet skal have på plads for en ny kunde, fx ID, aftalebrev og Creditro. |
| **Afvist kunde** | En kunde, som firmaet har afvist i Creditro. Der kan ikke arbejdes på kundens opgaver. |

## Roller

| Rolle | Hvad må rollen? |
| --- | --- |
| **Medarbejder** | Arbejde med kunder og opgaver. |
| **Teamleder** | Desuden fordele opgaver, rette kollegers frister og tidsforbrug, vedligeholde skabeloner og fælles firmainstrukser og forbinde regnskabsprogrammer under **Fælles login**. |
| **Underskrivende revisor** | Desuden vedligeholde skabeloner og fælles firmainstrukser. |
| **Firmaadministrator** | Desuden styre brugere og adgang, firmaets stamdata og import af kunder og opgaver. |

En medarbejder kan have flere roller. Hvem der selv må afslutte en bestemt opgavetype, og hvem der skal have en kollega til at godkende, indstiller firmaet for hver medarbejder.

[Brugermanualens startside](https://github.com/tobenski/RevisorAI-manual/wiki)
