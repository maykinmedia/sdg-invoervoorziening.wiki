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
De specifieke teksten API wordt geautomatiseert getest met behulp van de [API Testvoorziening](https://api-test.nl). De ATV is vrij te gebruiken na registratie.

[![Status badge](https://shields.api-test.nl/endpoint.svg?style=for-the-badge&url=https%3A//api-test.nl/api/v1/provider-latest-badge/1ddb592c-6de2-4f5b-a817-5a5cfd909df2/)](https://api-test.nl/server/8/a1da2218-e7b3-4685-8b4f-29402c030860/1ddb592c-6de2-4f5b-a817-5a5cfd909df2/latest/)

De API wordt getest met postman [testscripts](https://github.com/maykinmedia/sdg-invoervoorziening/tree/master/testscripts)

## Specifieke testen API openstaande vragen
- wat zijn de ingestelde rate limits?
- wat is het proces voor uitgifte API key's?
