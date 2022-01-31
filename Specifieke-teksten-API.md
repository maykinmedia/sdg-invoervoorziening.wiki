# API afspraken
- De data de die met de API wordt ontsloten is publieke data en deze dient laagdrempelig direct toegankelijk te zijn.

## Welke standaarden zijn gevolgd

Dit resulteert in een gestandaardiseerde API die gebaseerd is op:
- Dit zijn de [OpenAPI](https://www.forumstandaardisatie.nl/open-standaarden/openapi-specification) [](https://www.forumstandaardisatie.nl/open-standaarden/openapi-specification) [Specification](https://www.forumstandaardisatie.nl/open-standaarden/openapi-specification) en
- de [REST-API Design Rules](https://www.forumstandaardisatie.nl/open-standaarden/rest-api-design-rules).

## SDG informatiemodel

De API specificatie is gebaseerd op het SDG informatiemodel.

De OAS voldoet aan de volgende eisen:
- de naamgeving van de attributen volgt de naamgeving in het informatiemodel, tenzij er goede redenen zijn om hiervan af te wijken.
- ieder attribuut volgt het formaat voorgeschreven in de informatiemodel.
- ieder attribuut wordt voorzien van een description en example

## Non-functionals
### Beveiliging API

De Producten API ontsluit de productbeschrijvingen naar de nationale portalen en mogelijk ook naar gemeenten en andere geïnteresseerden. De productbeschrijvingen zijn publieke data.
- De Producten API is publiek toegankelijk om te lezen

Afnemers moeten de zekerheid hebben dat zij de door gemeenten beheerde teksten ophalen
- De Producten API authenticeert zichzelf met een certificaat, opdat de Nationale portalen de zekerheid hebben productteksten van gemeenten te publiceren.
- De NP halen daartoe gegevens op bij het domein vng.nl
- We accepteren alleen TLS 1.2 & 1.3 & door het NCSC goedgekeurde cipher suites (overeenkomstig de digikoppeling security @@@document verwijzing)
- SSL Labs geeft een minimale score van "A"
- Internet.nl geeft een minimale site score van 80%
   - IPv6 wordt nu door de invoervoorziening niet ondersteund. Nog nader te bepalen of dit een eis is.

### Snelheid
- Anonieme afnemers hebben geen garantie op responstijd
- Bekende afnemers (met API key) kunnen onbeperkt opvragen met een gegarandeerde responsetijd:
  - Enkelvoudige opvragingen (één product van één gemeente) maximaal 0,1 seconden
  - Meervoudige opvragingen maximaal 0,5 seconden

### Capaciteit 
- Anonieme afnemers kunnen onbeperkt opvragen, maar worden bij grote aantallen in de snelheid geknepen.
- Aan bekende afnemers (voor nu 4 portalen) moet kunnen worden gegarandeerd dat 10 productbeschrijvingen per seconde kunnen worden opgehaald.
Deze eisen gelden als de voorlopige eisen, totdat deze op basis van daadwerkelijke gebruik gegevens kunnen worden vastgesteld.

## Testen
- De API is te testen/proberen via Swagger en de wens is nog om een publieke postman collectie op te zetten om te testen?
- De API's kunnen door de partijen over en weer worden getest in een ketentestomgeving.
   - bij voorkeur is de ketentestomgeving gelijk aan de acceptatieomgeving.

## API open vraagstukken
- uitgifte API key's?
- instelling rate limiting?
- opzet postman collectie tbv testen?
- publictie API op developer.overheid.nl?
- IPV6


# Invoervoorziening specifieke teksten API 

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
De specifieke teksten API wordt getest met behulp van de API Testvoorziening. Om deze testen te kunnen bekijken is een account op de ATV nodig.

