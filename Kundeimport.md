**Udkast til version 1.0.0.** CSV-importen er under udvikling. Brug denne side til at forberede firmaets kundeliste. Trinene i appen færdiggøres ved afprøvningen.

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
| 11. Regnskabsprogram | Programmets navn. En eventuel API-tilslutning foretages særskilt. |
| 12. Vi laver regnskab | Ja/nej til, om revisionsfirmaet udarbejder årsregnskabet. |
| 13. Acontofakturering | Ingen, månedlig, kvartalsvis eller halvårlig. |
| 14. Note om kunden | Praktisk besked, fx hvordan kunden afleverer bilag. |
| 15. Koncernrolle | For selskaber. Uden for koncern, administrationsselskab eller øvrigt selskab i koncernen. |
| 16. Erklæringstype | Ingen erklæring, assistance, review, udvidet gennemgang eller revision. |
| 17. Erklæring gælder fra regnskabsår | Første regnskabsår for den valgte erklæring, fx 2026. |
| 18. Skatteordning | Almindelig beskatning, kapitalafkastordningen (KAO) eller virksomhedsordningen (VSO). |
| 19. DPR | Ja/nej til indkomst- og formueopgørelse. |
| 20. Ægtefællens kundenummer | Ægtefællens egen kundepost, når aftalen omfatter ægtefællens selvangivelse. |
| 21. Budget for andelsboligforening | Ja/nej til at udarbejde budget. |
| 22. Forbrugsopgørelse for andelsboligforening | Ja/nej til at udarbejde forbrugsopgørelsen. |

## Sådan er importen planlagt

1. Vælg kundelisten som CSV. Knyt hver kolonne til det ønskede felt, eller vælg **Bruges ikke**. Kolonnerne kan stå i vilkårlig rækkefølge.
2. Gennemgå forhåndsvisningen. Kontrollér især kundenumre, kundernes kontaktmail og de interne kundeansvarlige. En række med manglende oplysninger eller et tvetydigt match skal afklares før import af rækken.
3. Ved genimport sammenholdes rækken med kundenummeret i det valgte firma. Uændrede rækker springes over. Gennemgå og godkend foreslåede ændringer, før eksisterende oplysninger overskrives.
4. Efter godkendelsen kan du afstemme antallet af oprettede, oversprungne og afviste rækker mod kundelisten. Kundeimporten skal bevare firmaets særskilte kundegodkendelse og undgå at oprette en åben *Kundeoprettelse*-opgave ved import og genimport.

[Til brugermanualens startside](https://github.com/tobenski/RevisorAI-manual/wiki)