# Opgaveimport

Som firmaadministrator åbner du **Administration → Import → Opgaver**. Brug én CSV-række pr. selvstændig opgave. Kunden skal allerede findes i firmaet. Ved opstart kan du først bruge [kundeimporten](https://github.com/tobenski/RevisorAI-manual/wiki/Kundeimport).

## Vælg liste og fælles værdier

Gem arket som **CSV UTF-8** med kolonneoverskrifter og komma eller semikolon som separator. Bevar kundenumre som tekst, fx `0024`. Vælg **Vælg CSV-fil** og derefter **Tilknyt felter**. Grænsen er 2.000 datarækker, 100 kolonner og 2 MB pr. fil.

| Liste | Sådan tilknytter du felterne |
| --- | --- |
| Momsliste for ét kvartal | Tilknyt kolonnen med kundenummer. Vælg *Moms* som fælles opgavetype, og skriv fx *3. kvartal 2026* som fælles periode. |
| Flere momsperioder | Vælg *Moms* som fælles opgavetype. Tilknyt kolonnerne med kundenummer og periode. |
| Gennemgang af bogført periode | Vælg *Gennemgang af bogført periode* som fælles type eller under **Match opgavetyper**. Tilknyt **Periodestart** og **Periodeslutning**, fx `2026-03-12` og `2026-05-08`. Du kan også angive intervallet som **Periode**, fx `12.03.2026 – 08.05.2026`. Gennemgangen er enkeltstående. |
| Flere opgavetyper | Tilknyt opgavetype, kundenummer og periode til hver sin kolonne. Under **Match opgavetyper** vælger du én gang for hver betegnelse, fx *Selskabsregn.* → *Årsregnskab for selskab*. Tallet ud for betegnelsen viser, hvor mange rækker valget gælder. |

Lad ekstra kolonner stå på **Bruges ikke**. En fast værdi gælder hele listen. Hvis du knytter det samme felt til en kolonne, bruges værdien fra kolonnen på hver række.

## Periode, ansvarlig og frister

Kundenummer, opgavetype og periode skal være kendt for hver række. Periode kan fx være *2026-10*, *Oktober 2026*, *3. kvartal 2026*, *2. halvår 2026* eller *2026*. Et årsregnskab bruger kundens balancedato til at finde periodeslutningen. Du kan også angive periodeslutningen direkte.

| Felt | Hvordan værdien bestemmes |
| --- | --- |
| Ansvarlig | En aktiv medarbejders initialer, arbejdsmail eller entydige navn. Ved ny oprettelse bruges kundens faste medarbejder, når feltet er tomt. Ved genimport bevares opgavens ansvarlige, medmindre du angiver og godkender en ændring. |
| Periodeslutning og tidligste startdato | Datoer skrives som ÅÅÅÅ-MM-DD. For et afsluttet tidsrum foreslås dagen efter periodeslutningen som startdato. Ved en fri periodetekst kan du tilknytte en dato. |
| Intern og officiel frist | Importen anvender pilotens fristregler for moms, bogføring og selskabsregnskab, når oplysningerne er tilstrækkelige. Tilknyt ellers en frist eller angiv den som fælles værdi. Kontrollér begge datoer under **Se felter**. |
| Forventede minutter og gentagelse | Uden en værdi foreslås standardtiden 30 minutter, som erstattes af opgavetypens eller kundens tid under **Administration → Opgaver → Tidsforbrug**, og *Enkeltstående*. Du kan tilknytte minutter og fx *Månedlig*, *Kvartalsvis* eller *Årlig* fra filen. |

## Godkend og kontrollér

1. Vælg **Gennemgå opgaver**. Se antallet pr. opgavetype. Kontrollér kunde, periode, ansvarlig og frist pr. række. **Se felter** viser også startdato, begge frister, tidsestimat og gentagelse.
2. Gå tilbage til **Tilknyt felter**, hvis et typematch er forkert. Ved ukendt kunde, tvetydig medarbejder eller manglende frist viser rækken, hvad du skal afklare. Åbn **Ret rækken** på en række til afklaring for at rette værdierne eller vælge ansvarlig og opgavetype på en liste. Vælg derefter **Gennemgå rækken igen**.
3. Kundenummer, opgavetype og periode bruges til at genkende en selvstændig opgave. En uændret række springes over. Markér **Godkend ændring** for at tildele en eksisterende opgave til en anden medarbejder. **Godkend alle ændringer** over tabellen markerer alle rækker med status *Ændring* på én gang. Ret eksisterende frister og gentagelser på selve opgaven. Afsluttede opgaver, opgaver til godkendelse og igangværende overdragelser kræver særskilt behandling ved ejerskifte.
4. Vælg **Godkend import**. Siden ruller op til linjen, der viser, hvor langt importen er nået. Afstem oprettede, opdaterede, oversprungne og afviste rækker med listen. Afklarede rækker kan gemmes, mens afviste rækker bliver stående i resultatet. Ved en afbrudt forbindelse kan du genindlæse den samme fil og gennemgå resultatet igen.
5. Åbn kunden eller **Firmaets opgaver** for at kontrollere de gemte opgaver. Medarbejderen kan følge egne opgaver på **Min dag**. Kundegodkendelsen og de almindelige arbejdsregler gælder efter importen.

[Brugermanualens startside](https://github.com/tobenski/RevisorAI-manual/wiki)
