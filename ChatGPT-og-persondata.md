# Hvad ChatGPT modtager fra RevisorAI

*Gælder firmaer, der har forbundet deres eget ChatGPT-arbejdsområde med RevisorAI.*

Når en medarbejder beder ChatGPT hente oplysninger fra en opgave, fx opgavens instrukser eller periodens posteringer, sender RevisorAI kun det, opgaven kræver. Før svaret forlader RevisorAI, bliver det beskyttet sådan:

| Oplysning | Hvad ChatGPT ser |
| --- | --- |
| Fuldt CPR-nummer, fx `010190-1234` eller `0101901234`, i ethvert felt | `[CPR udeladt]` |
| Tekst, der kan afsløre helbred eller fagforeningsforhold, fx en postering *Sygedagpenge maj* eller *Kontingent 3F* | `[Tekst udeladt: mulig helbreds- eller fagforeningsoplysning]` |
| Beløb, konto, dato og bilagsreference på samme postering | Vises som normalt, så kontrollen kan gennemføres |
| Firmaets egne instrukser (omfang **Firma**) | Ordlyden vises. Et CPR-nummer i teksten maskeres stadig. |

Originalerne ændres ikke. Du kan fortsat åbne bilaget i firmaets SharePoint og se den fulde posteringstekst i RevisorAI, hvis du har adgang til opgaven.

Filteret er bevidst bredt. Det kan derfor ske, at en uskyldig tekst, fx en udgift til *Lægehuset ApS*, også bliver udeladt for ChatGPT. Vurdér i så fald posteringen selv i RevisorAI.

## Hvis du går i stå

| Hvad ser du? | Hvad gør du? |
| --- | --- |
| ChatGPT siger, at en tekst er udeladt | Åbn opgaven i RevisorAI og læs posteringen der. Indsæt ikke selv teksten i chatten, hvis den indeholder CPR, helbred eller fagforening. |
| Et CPR-nummer står alligevel i ChatGPT | Stop arbejdet, og skriv straks til **persondata@tobenski.dk** med opgavens id og tidspunkt, men uden selve nummeret. |

[Brugermanualens startside](https://github.com/tobenski/RevisorAI-manual/wiki)
