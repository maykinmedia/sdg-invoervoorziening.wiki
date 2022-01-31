## Algemene API afspraken
- De data de die met de API wordt ontsloten is publieke data en deze dient laagdrempelig direct toegankelijk te zijn.

## Welke standaarden zijn gevolgd
### Welke keuzen binnen de standaard zijn gemaakt
### Welke aanvullende keuzen zijn gemaakt

## Specifieke teksten API specificatie

De API specificatie is beschikbaar in het Open API Specification (OAS) versie 3 formaat.

| Versie             | API specificatie |
|:-------------------|:-----------------|
| latest             | [ReDoc](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/maykinmedia/sdg-invoervoorziening/master/src/openapi.yaml), [Swagger](https://petstore.swagger.io/?url=https://raw.githubusercontent.com/maykinmedia/sdg-invoervoorziening/master/src/openapi.yaml) |

Zie: [Alle versies en wijzigingen](https://github.com/maykinmedia/sdg-invoervoorziening/blob/master/CHANGELOG.rst)

## API endpoints

De endpoints voor de specifieke teksten API 

| omgeving           | adres  |        |        |        |        |
|:-------------------|:-------|:-------|:-------|:-------|:-------|
|Test                | https://sdg-invoervoorziening.maykin.nl/api/v1/| [catalogi](https://sdg-invoervoorziening.maykin.nl/api/v1/catalogi) | [producten](https://sdg-invoervoorziening.maykin.nl/api/v1/producten) | [organisaties](https://sdg-invoervoorziening.maykin.nl/api/v1/organisaties) | [locaties](https://sdg-invoervoorziening.maykin.nl/api/v1/locaties) |
|Acceptatie          | https://pdc-acc.data.vng.nl/sdg/api/v1/|  [catalogi](https://pdc-acc.data.vng.nl/sdg/api/v1/catalogi) | [producten](https://pdc-acc.data.vng.nl/sdg/api/v1/producten) | [organisaties](https://pdc-acc.data.vng.nl/sdg/api/v1/organisaties) | [locaties](https://pdc-acc.data.vng.nl/sdg/api/v1/locaties) |
|Productie           | https://pdc.data.vng.nl/sdg/api/v1/| [catalogi](https://pdc.data.vng.nl/sdg/api/v1/catalogi) | [producten](https://pdc.data.vng.nl/sdg/api/v1/producten) | [organisaties](https://pdc.data.vng.nl/sdg/api/v1/organisaties) | [locaties](https://pdc.data.vng.nl/sdg/api/v1/locaties) |

## API vraagstukken

- uitgifte API key's?
- instelling rate limiting?
- inrichting certificaten?
- instellingen security / TLS configuratie?
- opzet postman collectie tbv testen?
- publictie API op developer.overheid.nl?