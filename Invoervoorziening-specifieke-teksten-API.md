## Open API Specificatie (OAS)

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

## Verificatie van de beveiligingsinstellingen:
- de TLS configuratie voldoet op basis van de analyse van SSL labs: https://www.ssllabs.com/ssltest/analyze.html?d=pdc-acc.data.vng.nl&hideResults=on 
- Ook de productie omgeving voldoet: https://www.ssllabs.com/ssltest/analyze.html?d=pdc.data.vng.nl&hideResults=on
- ook internet.nl test geeft een goede score van > 80% zie: https://internet.nl/site/pdc.data.vng.nl/1482553/#control-panel-29

## Uitproberen in Swagger
De specifieke teksten API kan bijvoorbeeld met Swaggerhub uitgeprobeerd worden
- https://app.swaggerhub.com/apis/APIStrategy/sdg-invoervoorziening_api/1.0.0

## Testen met de API Testvoorziening (ATV)
De specifieke teksten API wordt geautomatiseert getest met behulp van de [API Testvoorziening](https://api-test.nl).

Hier vind je de postman [testscripts](https://github.com/maykinmedia/sdg-invoervoorziening/tree/master/testscripts)

Om de testen te kunnen bekijken kun je je eenvoudig registreren op de ATV.

## Specfifieke testen API open vragen
- instelling rate limiting?
- uitgifte API key's?
- opzet postman collectie tbv testen?

