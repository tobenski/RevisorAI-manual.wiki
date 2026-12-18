# Fælles login til Dinero og Numina

Teamledere og firmaadministratorer kan forbinde firmaets Dinero- eller Numina-adgang én gang og derefter knytte kundernes regnskaber til den.

## Tilslut

1. Åbn **Administration → Fælles login**.
2. Vælg **Tilslut Dinero** eller **Tilslut Numina**, og godkend adgangen hos leverandøren.
3. På **Match regnskaber** sammenholder du navn og regnskabs-ID med kundemapperne. Et entydigt navnesammenfald er foreslået på forhånd, men kontrollér det. Vælg **Spring over** for de øvrige, og afslut med **Bekræft valgte regnskaber**.

Du kan også senere åbne **Regnskabsprogram → API-forbindelse → Vælg regnskab fra fælles login** på kunden.

## Frakobl

1. Åbn **Administration → Fælles login**, fold forbindelsen ud, og vælg **Frakobl login**.
2. RevisorAI sletter sin kopi af adgangen. Ved Dinero tilbagekaldes adgangen også hos Visma Connect, og du vender tilbage til listen.
3. Ved Numina, eller hvis Visma ikke bekræfter tilbagekaldelsen, viser siden en besked. Fjern da RevisorAI under tilknyttede apps hos leverandøren for at lukke adgangen helt.

Kundetilknytningerne bevares, men opslag virker først igen, når et login er tilsluttet på ny.

## Hvis noget går galt

- **"Den fælles adgang skal kontrolleres eller tilsluttes igen"**: Leverandøren har afvist adgangen. Vælg **Tilslut … igen** under Fælles login.
- **Fanen Fælles login mangler**: Kun teamledere og firmaadministratorer har adgang.

[Brugermanualens startside](https://github.com/tobenski/RevisorAI-manual/wiki)
