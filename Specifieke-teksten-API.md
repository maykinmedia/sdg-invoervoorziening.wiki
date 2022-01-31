# Algemene API afspraken
- De data de die met de API wordt ontsloten is publieke data en deze dient laagdrempelig direct toegankelijk te zijn.


## Welke standaarden zijn gevolgd
### SDG informatiemodel

De API specificatie is gebaseerd op het SDG informatiemodel.

### Open API Specification

Dit resulteert in een gestandaardiseerde API die gebaseerd is op:
- We ontwikkelen API-first in lijn met de NL API strategie en de recent gepubliceerde API standaarden bij het forum standaardisatie. 
   - Dit zijn de OpenAPI Specification en 
   - de REST-API Design Rules.

### Welke aanvullende keuzen zijn gemaakt
- ieder element wordt voorzien van een description en example

## Beveiliging API
De Producten API ontsluit de productbeschrijvingen naar de nationale portalen en mogelijk ook naar gemeenten en andere geïnteresseerden. De productbeschrijvingen zijn publieke data.
- De Producten API is publiek toegankelijk om te lezen
Afnemers moeten de zekerheid hebben dat zij de door gemeenten beheerde teksten ophalen
- De Producten API authenticeert zichzelf met een (PKI) certificaat, opdat de Nationale portalen de zekerheid hebben productteksten van gemeenten te publiceren.
- De NP halen daartoe gegvens op bij het domein vng.nl

## Snelheid
- Anonieme afnemers hebben geen garantie op responsetijd
- Bekende afnemers (met API key) kunnen onbeperkt opvragen met een gegarandeerde responsetijd:
  - Enkelvoudige opvragingen (één product van één gemeente) maximaal 0,1 seconden
  - Meervoudige opvragingen maximaal 0,5 seconden
## Capaciteit 
- Anonieme afnemers kunnen onbeperkt opvragen, maar worden bij grote aantallen in de snelheid geknepen.
- Aan bekende afnemers (voor nu 4 portalen) moet kunnen worden gegarandeerd dat 10 productbeschrijvingen per seconde kunnen worden opgehaald.
Deze eisen gelden als de voorlopige eisen, totdat deze op basis van daadwerkelijke gebruikgegevens kunnen worden vastgesteld.

## Testen

# Invoervoorziening

## Specifieke teksten API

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

## Uitproberen specifieke teksten API in Swagger
- https://app.swaggerhub.com/apis/APIStrategy/sdg-invoervoorziening_api/1.0.0

## API vraagstukken

- uitgifte API key's?
- instelling rate limiting?
- inrichting certificaten?
- instellingen security / TLS configuratie?
- opzet postman collectie tbv testen?
- publictie API op developer.overheid.nl?