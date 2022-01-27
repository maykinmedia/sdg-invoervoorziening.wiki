# Uitgangspunten
Uitgangspunt is dat het domein vng.nl stabiel genoeg is om de data > 10 jaar beschikbaar te blijven stellen. Er zijn immers nu 352 gemeenten die samen de vereniging vormen en de kans dat die alle gezamenlijk besluiten om nu de vereniging van naam te doen veranderen is klein.  

De VNG is sinds 28-02-1912 geregistreerd bij de KvK. Om duidelijk onderscheid te maken voor de data die we ontsluiten en de applicatie die we aanbieden aan de leden worden 2 subdomeinen voorgesteld.  

Uitgangspunt is dat we **pdc.vng.nl** als basis gebruiken voor de invoervoorziening.  

Voorstel is dat we **data.vng.nl** als basis gaan gebruiken voor de ontsluiting van databronnen die we als VNG zijnde namens de leden ontsluiten.

## Verdere uitwerking
Om expliciet te maken dat gebruikers die van de invoervoorziening gebruik willen maken inloggen op de juiste invoervoorziening hanteren we als volledige domeinnaam voor de invoervoorziening:

-	https://pdc.vng.nl/sdg
-	Bezoekers die navigeren naar https://pdc.vng.nl/ worden ge-redirect naar https://pdc.vng.nl/sdg
-	De pagina https://pdc.vng.nl/sdg toont de inlogpagina van de voorziening. Hier kunnen gebruikers direct inloggen of via een verwijzing op de pagina terug navigeren naar vng.nl of de single digital gateway product pagina: https://www.vngrealisatie.nl/onderwerpen/single-digital-gateway 

Om duidelijk onderscheid te maken tussen de (Linked en / of Open) Data die VNG beschikbaar stelt en de toegang tot die data die VNG middels API’s organiseert gebruiken we voor de API de URI:  

-	https://pdc.vng.nl/sdg/api/v1/{path} als URI voor de projectfase
-	https://pdc.data.vng.nl/sdg/api/v1/{path}  als definitieve publieke URI voor de API van de Invoervoorziening.

De resources die met de API worden ontsloten komen dan beschikbaar op:
-	https://pdc.data.vng.nl/sdg/api/v1/producten 
> Deze URL voldoet aan de NL API Strategie

### API endpoints

De endpoints voor de specfieke teksten API 

| omgeving    | adres  | voorbeeld path | 
|:-------------------|:-------|:-------|
|Test                | https://sdg-invoervoorziening.maykin.nl/api/v1/| https://sdg-invoervoorziening.maykin.nl/api/v1/organisaties|
|Acceptatie          | https://pdc-acc.data.vng.nl/sdg/api/v1/| https://pdc-acc.data.vng.nl/sdg/api/v1/catalogi|
|Productie           | https://pdc.data.vng.nl/sdg/api/v1/| https://pdc-acc.data.vng.nl/sdg/api/v1/producten|

## OTAP en Beheer
Bij SDG maken we gebruik van een OTAP straat. Dat wil zeggen:
De leverancier heeft per developer een eigen Ontwikkel omgeving en 1 centrale test omgeving waar de software voor de eerste keer wordt geïmplementeerd. Deze omgeving is alleen beschikbaar voor de leverancier en voor de betrokkenen vanuit VNG. 
VNG organiseert een Acceptatie omgeving en een Productie omgeving. De Productie omgeving is beschikbaar op de bovengenoemde URI’s. de Acceptatieomgeving is beschikbaar op 
-	https://pdc-acc.vng.nl 
De Acceptatieomgeving en de Beheer omgeving worden na afloop van het ontwikkel traject / project afgeschermd van het publieke internet dmv ip-adres filtering.

## DNS records
### aangevraagd:
| naam               | type  | waarde               | ttl   |
|:-------------------|-------|:---------------------|------:|
|pdc.vng.nl          | A     | 52.142.236.51        | 3600  |
|data.vng.nl         | CNAME | pdc.vng.nl           | 3600  |

### nog te regelen:
| naam               | type  | waarde               | ttl   |
|:-------------------|-------|:---------------------|------:|
|pdc-acc.vng.nl      | A     | nntb                 | 3600  |
|pdc.data.vng.nl     | CNAME | pdc.vng.nl           | 3600  |
|pdc-acc.data.vng.nl | CNAME | pdc-acc.vng.nl       | 3600  |

---

##Todo:  
[] 3 records aanvragen. 
[] huidige CNAME record verwijderen. 
