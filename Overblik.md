# Overblik: kapacitetsplan og chefoverblik

Vælg **Overblik** i venstremenuen for at se, om teamet har tid nok til opgaverne de kommende uger. Siden har fanen **Kapacitetsplan**, som alle kan se, og fanen **Chefoverblik**, som kun teamledere kan se.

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

Klik på en boks for at se ugens opgaver og frister for medarbejderen. Står der **Arbejdsuge mangler** under et navn, har medarbejderen ingen arbejdsuge, og planen regner med nul timer. Se [Arbejdstid og fravær](https://github.com/tobenski/RevisorAI-manual/wiki/Arbejdstid-og-fravaer).

Planen medregner både oprettede opgaver og kommende perioder, der endnu ikke er oprettet. De står med **(forventet)** efter navnet.

### Frister i fare

Listen under skemaet viser kunden, opgaven, den ansvarlige, fristen og hvor mange timer der mangler for at nå den. Vælg en medarbejder i listen for kun at se vedkommendes frister.

### For teamledere

- Ret firmaets **Reserve (%)** øverst, og vælg **Gem reserve**.
- Vælg **Med ekstra timer** i stedet for **Normal arbejdstid** for at se planen med registreret overarbejde.
- Klik på en medarbejders uge, og brug **Afprøv ekstra timer** for at se, om fx 5 ekstra timer løser tidsmanglen. Vælg **Gem scenarie**, hvis det skal med i planen.
- Klik på medarbejderens navn for at rette arbejdstid og fravær.

## Chefoverblik

**Chefoverblik** samler alle firmaets aktive opgaver **Pr. medarbejder** og **Pr. opgavetype** og viser de **Nærmeste frister**.

Under **Hent overblik** kan du hente lister som Excel-fil eller udskrive dem, fx **Alle aktive opgaver**, **Til godkendelse**, **Frist inden 30 dage** eller **Afsluttet i år**.

[Brugermanualens startside](https://github.com/tobenski/RevisorAI-manual/wiki)
