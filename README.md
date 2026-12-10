# Kampuksen lounaslistat

Lappeenrannan Skinnarilan kampuksen lounaslistat, päivän uutinen ja opiskelijatapahtumat.

**Sivu:** https://arvov123.github.io/ruokalista/

Sivu generoidaan Activepieces-flowlla joka aamu klo 6 (Europe/Helsinki) ja commitataan tähän repoon.

## Lähteet

- Ruokalistat: https://skinfo.dy.fi/api/complete.json
- Opiskelijatapahtumat: https://api.kide.app/api/products?city=Lappeenranta&productType=1
- Uutiset: https://www.esaimaa.fi/feed
- Hinnat ja aukioloajat: ravintoloiden omat sivut (ylläpidetään flown koodissa)

## Haarojen käyttö

- `main` — tuotanto. GitHub Pages julkaisee tämän. Vain ajastettu ajo ja hyväksytyt julkaisut.
- `test` — testiajot. Sivu ei julkaise täältä, joten tänne voi testata vapaasti.

Flow'n koodistepin `branch`-syöte määrää kohdehaaran: `main` tuotannossa, `test` testatessa.

## Tiedostot

- `index.html` — koko sivu (CSS ja pieni päivänvaihtoskripti sisällä). Generoitu, älä muokkaa käsin.
