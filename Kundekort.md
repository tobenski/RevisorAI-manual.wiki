# Kundekort

Vælg **Kunder** i venstremenuen, og klik på kunden for at åbne kundekortet. En ny kunde opretter du med **+ Ny kunde**. Kundekortet har fem faner:

- **Stamdata**: kundens oplysninger og opgaveaftaler, fx momsperiode, løbende bogføring og årsregnskab. RevisorAI opretter kundens opgaver ud fra aftalerne.
- **Aktive opgaver**: kundens åbne opgaver.
- **Kundeopstart**: tjeklisten for en ny kunde. Se nedenfor.
- **Historik**: hvad der er sket på kunden, og kundens afsluttede opgaver.
- **Ophør**: slet eller afslut en kunde. Kun for teamledere og administratorer.

## Kundens mappe i SharePoint

På fanen **Stamdata** åbner linket **Dokumenter** kundens egen mappe i SharePoint i en ny fane. Findes mappen ikke endnu, opretter RevisorAI den automatisk første gang, du klikker. For en kunde, som firmaet har afvist, oprettes ingen mappe. Mappen hedder kundenummer og navn, fx *472 - Svendsens El A-S*. Tegn, som SharePoint ikke tillader i mappenavne, fx `/`, bliver erstattet med en bindestreg, og et punktum til sidst udelades. Kundens navn i RevisorAI bevares, som det er skrevet.

## Registrér solcelleanlæg og årets produktion

Alle medarbejdere i firmaet kan registrere anlægget. En kunde med kundetypen **Solcellekunde** har fanen **Solcelleanlæg** på kundekortet. Har en privatperson eller en personlig virksomhed et anlæg, vælger du **Registrér solcelleanlæg** nederst på fanen **Stamdata**. Fanen vises derefter fast på kunden.

1. Udfyld **Tilslutningsår** og **Anlægsstørrelse (kW)**, hvis du kender dem.
2. Skriv årets aflæsning i **Årets produktion**. Tidligere år står nedenfor og kan rettes.
3. Vælg **Gem solcelleanlæg**.

Har ejeren både et anlæg og andre opgaver hos jer, er anlægget sin egen kunde. Skriv ejerens kundenummer i **Hovedkunde (kundenummer)**. Så står der et link til hovedkunden øverst på solcellekunden og et link til solcellekunden øverst på hovedkunden.

Et tomt felt betyder, at produktionen ikke er oplyst. Skriv 0, hvis anlægget ikke har produceret. Under **Historik** kan du se, hvem der har ændret et tal, og hvad det var før. Mange kunder på én gang kan du indlæse under **Administration → Import → Kunder**.

## Kundeopstart

Fanen **Kundeopstart** på kundekortet viser de punkter, firmaet skal have på plads, før og mens arbejdet for en ny kunde begynder. Alle medarbejdere i firmaet kan registrere punkterne.

### Åbn tjeklisten

1. Vælg **Kunder** i menuen og åbn kunden. En ny kunde opretter du med **+ Ny kunde**.
2. Vælg fanen **Kundeopstart**.

Punkterne er samlet i grupperne **Kundegodkendelse**, **Ansvar og opstartsopgave**, **Aftaler og fuldmagter** og **Adgange og systemer**. **LassoX-rapport** vises kun for kunder med kundetypen *Selskab*.

### Fuldfør ét punkt

Et åbent punkt står som **Mangler**. Vælg datoen i feltet ud for punktet, og klik på **Fuldfør**. Dags dato er valgt på forhånd. Punktet viser derefter fx **Fuldført den 14/12-26**.

### Fuldfør alle manglende punkter på én gang

Når mindst to punkter mangler, står **Fuldfør alle manglende punkter** nederst på fanen.

1. Kontrollér, at alle de manglende punkter faktisk er gennemført.
2. Vælg datoen i **Udført den**.
3. Klik på **Fuldfør alle manglende punkter**.

Alle punkter, der stod som **Mangler**, får samme udførelsesdato. Punkter, der allerede var fuldført, beholder deres dato. **Firmaets egenvurdering i Creditro** (Godkendt eller Afvist) og **Fast medarbejder og opstartsopgave** registreres fortsat hver for sig, fordi de er valg og ikke blot afkrydsninger.

### Eksisterende kunder: registrér kundeopstarten for alle på én gang

Kunder, som firmaet havde før RevisorAI, fx efter en [kundeimport](https://github.com/tobenski/RevisorAI-manual/wiki/Kundeimport), har allerede været gennem kundeopstarten i firmaets tidligere system. Firmaadministratoren kan registrere den samlet i stedet for at åbne hver kunde.

1. Vælg **Administration** og fanen **Kundeopstart**. Siden viser, hvor mange aktive kunder der mangler et eller flere punkter. Åbn **Vis de … kunder** for at se listen.
2. Fjern fluebenet ved de punkter, der ikke skal registreres. Ud for hvert punkt står, hvor mange kunder der mangler det. **LassoX-rapport** gælder kun kunder med kundetypen *Selskab*.
3. Vælg datoen i **Udført den**.
4. Sæt flueben i **Jeg bekræfter, at kundeopstarten er gennemført for disse kunder uden for RevisorAI**, og klik på **Registrér kundeopstart for … kunder**.

Siden viser derefter **Kundeopstart er registreret for … kunder**. Kun punkter, der stod som **Mangler**, bliver fuldført, og hver registrering får teksten *Samlet registrering af eksisterende kunde* på kundens fane **Historik**. Punkter, der allerede var fuldført, beholder deres dato. **Firmaets egenvurdering i Creditro: Godkendt** registreres kun for kunder, hvor KYC i Creditro er fuldført, og aldrig for en kunde, der er afvist. Ophørte kunder og kunder, der venter på sletning, springes over. Er en kunde registreret forkert, retter du den på kundens fane **Kundeopstart**.

### Ret en registrering

Vælg **Ret** ud for punktet. Brug **Gem dato** for at rette datoen, eller **Markér som mangler**, hvis punktet blev fuldført ved en fejl. Alle registreringer kan ses på fanen **Historik**.

### Firmaets afgørelse i Creditro

Når KYC er fuldført, vælger du afgørelsesdatoen under **Firmaets egenvurdering i Creditro** og klikker på **Godkendt** eller **Afvist**. En afvisning spærrer for arbejde på kundens opgaver.

### Ophør: slet eller afslut kunde

Fanen **Ophør** på kundekortet kan kun ses af teamledere og administratorer. Åbn **Kunder**, klik på kunden og vælg fanen **Ophør**. En teamleder kan slette, lade kunden ophøre og anmode om sletning. En administrator godkender eller afviser en anmodning om sletning.

- **Slet kunde** findes kun, når der ikke er registreret arbejde på kundens opgaver og ingen dokumenter. Brug den til en kunde, der er oprettet ved en fejl. Sæt flueben i bekræftelsen og klik **Slet kunde**. Kunden, kundeopstarten og de planlagte opgaver slettes helt, og du kommer tilbage til kundelisten med teksten **Kunden er slettet**. Kundens mappe i SharePoint bliver ikke slettet.
- **Ophør kunde** bruges, når kunden har registreret arbejde. Vælg **Ophørsdato**, skriv eventuelt en begrundelse og klik **Ophør kunde**. Kunden skjules på kundelisten, og der oprettes ingen nye opgaver. Planlagte opgaver uden registreret arbejde fjernes. Opgaver med registreret arbejde bliver stående, så de kan afsluttes. Historikken bevares.
- **Slet kunde med registreret arbejde** kræver to trin. En teamleder skriver en begrundelse, sætter flueben og klikker **Anmod om sletning**. Derefter godkender en administrator: øverst på kundelisten står **Venter på godkendelse af sletning** med et link til kunden. Kontrollér, at firmaet ikke skal opbevare dokumentationen længere, sæt flueben og klik **Godkend sletning**. Kunden og al dens historik slettes og kan ikke gendannes. Administratoren kan også vælge **Afvis sletning**, og teamlederen kan **Annullere anmodningen**. Er du både teamleder og administrator, udfører du de to trin hver for sig.
- Klik **Vis ophørte kunder** øverst på kundelisten for at se ophørte kunder. Åbn kunden og klik **Genoptag kunde** for at gøre den aktiv igen. Så oprettes opgaverne igen efter kundens stamdata.

[Kundeimport](https://github.com/tobenski/RevisorAI-manual/wiki/Kundeimport) · [Brugermanualens startside](https://github.com/tobenski/RevisorAI-manual/wiki)
