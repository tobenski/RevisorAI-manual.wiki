# Kundeimport

Som firmaadministrator kan du importere nye kunder og opdatere eksisterende kundekort under **Administration → Import → Kunder**. Du kan importere kundelisten først og opgaverne bagefter.

## Forbered kundelisten

Brug én række pr. kunde. Kun **kundenummer** og **kundenavn** er obligatoriske. Gem en kopi af det relevante ark som **CSV UTF-8** i Excel. Hvis kundenumrene har foranstillede nuller, skal de bevares som tekst. Kontrollér fx, at `0017` stadig står som `0017` i CSV-filen.

### Eksempel på kolonnevalg

| Kolonne i din liste | Eksempel på værdi | Vælg i importen |
| --- | --- | --- |
| Klientnr. | 0017 | Kundenummer |
| Gammel sortering | B | Bruges ikke |
| Firmanavn | Eksempel ApS | Kundenavn |
| Att. | Anna Eksempel | Kontaktperson |
| Kontaktmail | post@example.org | Mailadresse |

## Mulige felter

| Felt | Indhold |
| --- | --- |
| 1. Kundenummer | Obligatorisk. Firmaets eget nummer bruges også ved genimport. |
| 2. Kundenavn | Obligatorisk. Navn på virksomheden, foreningen eller personen. |
| 3. CVR-nr. | Otte cifre. Kan stå tomt for fx en privatperson. |
| 4. Kontaktperson | Navnet på kontaktpersonen hos kunden. |
| 5. Mailadresse | Én kontaktmail til kunden, fx en fælles postkasse. |
| 6. Kundetype | Selskab, personlig virksomhed, privatperson, andelsboligforening, forening, solcellekunde eller anden kunde. |
| 7. Kundeansvarlig | Den faste medarbejder i revisionsfirmaet. |
| 8. Balancedato | Regnskabsårets sidste dag, fx 30/06 eller 31/12. |
| 9. Momsperiode | Ingen moms, måned, kvartal eller halvår. |
| 10. Løbende bogføring | Ingen bogføring, bogfører selv, ugentlig, månedlig, kvartalsvis, halvårlig eller årlig. |
| 11. Regnskabsprogram | Programmets navn. En direkte forbindelse til programmet opretter du bagefter under **Administration → Fælles login**. |
| 12. Vi laver regnskab | Ja/nej til, om revisionsfirmaet udarbejder årsregnskabet. |
| 13. Acontofakturering | Ingen, månedlig, kvartalsvis, halvårlig eller årlig. |
| 14. Note om kunden | Praktisk besked, fx hvordan kunden afleverer bilag. |
| 15. Koncernrolle | For selskaber. Brug *Ikke i koncern*, *Administrationsselskab i koncern* eller *Øvrigt selskab i koncern*. |
| 16. Erklæringstype | Ingen erklæring, assistance, review, udvidet gennemgang eller revision. |
| 17. Erklæring gælder fra regnskabsår | Første regnskabsår for den valgte erklæring, fx 2026. |
| 18. Skatteordning | Brug *Almindelig*, *KAO* eller *VSO*. |
| 19. DPR | Ja/nej til indkomst- og formueopgørelse. |
| 20. Ægtefællens kundenummer | Ægtefællens egen kundepost, når aftalen omfatter ægtefællens selvangivelse. |
| 21. Budget for andelsboligforening | Ja/nej til at udarbejde budget. |
| 22. Forbrugsopgørelse for andelsboligforening | Ja/nej til at udarbejde forbrugsopgørelsen. |
| 23. Solceller tilslutningsår | Året anlægget blev tilsluttet, med fire cifre, fx 2012. |
| 24. Anlægsstørrelse (kW) | Anlæggets størrelse, fx 6 eller 5,85. |
| 25. Hovedkunde (kundenummer) | Ejerens kundenummer, når ejeren også er kunde hos jer. Hovedkunden skal være oprettet først. |
| 26. Solcelleproduktion 2012 (kWh) og frem | Én kolonne pr. år til og med indeværende år. Kolonner med navnet *Prod 2025* osv. bliver genkendt. |
| 27. Ansvarlig for moms | Initialer, arbejdsmail eller entydigt navn på den, der laver momsopgaven. Kunden skal have en momsperiode. |
| 28. Fast note til moms | Vises på momsopgaven og følger med til de næste perioder. |
| 29. Ansvarlig for bogføring | Den, der laver bogføringsopgaven. Kunden skal have en bogføringsperiode. |
| 30. Fast note til bogføring | Vises på bogføringsopgaven og følger med til de næste perioder. |
| 31. Ansvarlig for årsregnskab | Den, der laver årsregnskabet. Kunden skal have en regnskabsaftale og en balancedato. |
| 32. Ansvarlig for selvangivelse | Den, der laver selvangivelsen. Kræver en personlig kundetype. |
| 33. Første faktureringsmåned | Måneden for den næste acontofakturering, fx 03/2027. Er feltet tomt, begynder faktureringen i den aktuelle måned. |
| 34. Acontobeløb | Aftalt beløb i kroner ekskl. moms, fx 5.000. Kunden skal have en acontofakturering. |
| 35. Acontotekst | Vises som **Periode / opgave** på acontofaktureringen. |
| 36. Fast note til acontofakturering | Vises på acontofaktureringen og følger med til de næste. |
| 37. Vi laver selvangivelse | Ja/nej for personlige kundetyper. Skriv *Nej*, når fx et interessentskab kun skal have regnskab, fordi ejerne selv er kunder med hver sin selvangivelse. Tomt felt betyder Ja for nye kunder. |

Ansvarlig for moms, bogføring, årsregnskab og selvangivelse gælder både de åbne opgaver og de næste perioder. Kundens kundeansvarlige ændres ikke. Uden en værdi får den kundeansvarlige opgaven. Engagementsforespørgslen følger årsregnskabets ansvarlige. De faste noter til moms og bogføring lægges på alle kundens åbne perioder.

Har kunden allerede en åben acontofakturering, flyttes den til den første faktureringsmåned, hvis den ikke er påbegyndt. Det kræver, at du er teamleder eller opgaveansvarlig. Når en acontofakturering er afsluttet, følger de næste den aftalte rytme.

## Initialer på medarbejderne

Mange kundelister angiver den ansvarlige med initialer, fx `KPR`. Som firmaadministrator skriver du initialerne under **Administration → Brugere og adgang**. Brug **Tilknyt medarbejder** for en ny medarbejder, eller **Redigér** ud for en eksisterende, udfyld **Initialer** og vælg **Gem ændring**. Initialerne skal være entydige i firmaet. Derefter kan kolonnen med initialer tilknyttes **Kundeansvarlig** i importen.

## Importér kundelisten

1. Vælg **Vælg CSV-fil**. Gennemse udsnittet, og vælg **Tilknyt felter**. Både komma og semikolon kan adskille kolonnerne. Hver fil kan rumme op til 2.000 datarækker, 100 kolonner og 2 MB.
2. Vælg kundekortfelt for hver relevant kolonne. Lad øvrige kolonner stå på **Bruges ikke**. For kundeansvarlig kan du angive en aktiv medarbejders initialer, arbejdsmail eller et entydigt navn. Initialerne er dem, der står under **Administration → Brugere og adgang**. Store og små bogstaver er ligegyldige.
3. Vælg **Gennemgå kunder**. Kundenummeret genkender kundekortet i firmaet. Åbn **Se felter** for at kontrollere værdierne. Ved en ændring ser du den tidligere og den foreslåede værdi. Står en række som **Til afklaring**, kan du åbne **Ret rækken**, rette værdierne eller vælge den ansvarlige medarbejder på listen og vælge **Gennemgå rækken igen**. Vælger du en medarbejder for fx initialerne *DJ*, gælder valget også de andre rækker til afklaring med *DJ*. Markér **Godkend ændring** på de rækker, du vil opdatere, eller vælg **Godkend alle ændringer** over tabellen. Så markeres alle rækker med status *Ændring*, og du kan fjerne markeringen på enkelte rækker bagefter. Rækker til afklaring kommer ikke med. Tomme felter bevarer tidligere værdier.
4. Vælg **Godkend import**. Siden ruller op til linjen, der viser, hvor langt importen er nået. Resultatet viser hver række som **Oprettet**, **Opdateret**, **Oversprunget** eller **Afvist**. Kontrollér kundekortet under **Kunder**. Rækker, der stadig er til afklaring, afvises. Ret dem i filen, og indlæs den igen.

## Sæt kundetype og balancedato på kunder, der allerede er importeret

Lav en fil med kolonnerne **Kundenummer**, **Kundenavn**, **Kundetype**, **Balancedato** og **Vi laver regnskab**. Skriv balancedatoen uden årstal, fx `30/06`, og formatér kolonnen som tekst i Excel. Skriv *Ja* i **Vi laver regnskab**, når I udarbejder regnskabet. En kunde, der er importeret uden kundetype, står ellers til *Nej*, og så oprettes regnskabsopgaven ikke.

Når kunden har en kundeansvarlig, opretter RevisorAI opgaverne med det samme. Det første regnskab er for det regnskabsår, der er i gang på importdagen. Er det foregående år ikke færdigt, importerer du det først under **Opgaver** med perioden og kolonnen **Periodeslutning**. RevisorAI opretter så det næste år, når opgaven er afsluttet.

## Hvis en række kræver afklaring

- Kundenavnet må højst fylde 100 tegn og må ikke indeholde CPR-nummer eller tegnene `<` og `>`. Navne som *Svendsens El A/S* og *Brædstrup Fjernvarme A.m.b.a.* importeres uændret. Kun mappen i SharePoint får et tilladt navn.
- Et kundenummer må kun optræde én gang pr. fil. Bevar foranstillede nuller, og kontrollér nummeret mod kundelisten.
- Kontrollér kundetypen, når du medtager opgaveaftaler. Angiv fx *Selskab* for koncernrolle og *Andelsboligforening* for forbrugsopgørelse. Tilknyt erklæringstypen sammen med et eventuelt startår.
- Ægtefællens nummer skal tilhøre en eksisterende kunde. Ved opstart kan du importere begge kundekort først og derefter genimportere med tilknytningen.
- En beskyttet kundetype kræver den sædvanlige gennemgang på kundekortet. En direkte forbindelse til kundens regnskabsprogram opretter du under **Administration → Fælles login**.

Kundegodkendelsen registreres særskilt. Er kunderne eksisterende kunder, kan firmaadministratoren bagefter registrere kundeopstarten for dem alle under **Administration → Kundeopstart**, se [Kundekort](https://github.com/tobenski/RevisorAI-manual/wiki/Kundekort). Importen opretter ingen *Kundeoprettelse*-opgave. Opgaveaftaler på kundekortet kan udløse firmaets almindelige opgaver.

[Opgaveimport](https://github.com/tobenski/RevisorAI-manual/wiki/Opgaveimport) · [Brugermanualens startside](https://github.com/tobenski/RevisorAI-manual/wiki)
