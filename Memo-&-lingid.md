* Meteoroloogiliste- ja hüdroloogiliste andmete lisainfo - https://docs.google.com/document/d/1pDM7sDkQt_qHmsp6Ie9NNz6CQMySzuKwL5OQhccyCw0/edit?tab=t.0
* https://keskkonnaportaal.ee/et/avaandmed/kliimaandmestik
  * kirjeldus - https://keskkonnaportaal.ee/et/avaandmed/kliimaandmestik/kliimaandmestiku-kirjeldus
  * aegread, JSON - https://keskkonnaandmed.envir.ee/f_kliima_tund?aasta=eq.2023&kuu=eq.12
``` json
[
  {
    "jaam_kood": "AJPAKR01",
    "jaam_nimi": "Pakri",
    "aasta": 2023,
    "kuu": 12,
    "paev": 16,
    "tund": 22,
    "vaartus": null,
    "element_kood": "RH",
    "element_nimi_eng": "Relative humidity",
    "element_yhik_eng": "%",
    "avaandmed_ts": "2024-04-17T14:13:02.083022+03:00"
  },
...
]
```
  * jaamade andmed, asukohad - https://keskkonnaandmed.envir.ee/f_kliima_jaam_vaatlus
``` json
[
  {
    "jaam_kood": "AJHARK01",
    "jaam_nimi": "Tallinn-Harku",
    "jaam_nimi_eng": "Tallinn-Harku",
    "jaam_periood_algus": "1991-01-01T00:00:00",
    "jaam_periood_lopp": "3999-12-31T23:59:00",
    "pikkuskraad": 24.60287,
    "laiuskraad": 59.398122,
    "korgus_merepinnast_m": 33.16,
    "element_kood": "DPA008",
    "element_nimi": "Õhurõhk merepinnal (ööpäeva keskmine)",
    "element_nimi_eng": "Air pressure at sea level (daily avg)",
    "element_yhik_eng": "hPa",
    "vaatlus_periood_algus": "1991-01-01T00:00:00",
    "vaatlus_periood_lopp": "2003-10-31T23:59:00",
    "avaandmed_ts": "2024-12-05T07:12:45.5102+02:00"
  },
...
]
```
* seirevõrk, punktide asukohad - https://www.ilmateenistus.ee/meist/vaatlusvork/
---
* aktiivsed hoiatused - https://www.ilmateenistus.ee/ilm/prognoosid/hoiatused/
* hoiatused archive.orgis - https://web.archive.org/web/20231001000000*/https://www.ilmateenistus.ee/ilm/prognoosid/hoiatused/
* hoiatuste kriteeriumid - https://www.ilmateenistus.ee/ilmatarkus/kasulik-teada/hoiatuste-kriteeriumid/
---
# Maaamet
* haldusjaotus - https://geoportaal.maaamet.ee/est/ruumiandmed/haldus-ja-asustusjaotus-p119.html 
  * Maakond SHP - https://geoportaal.maaamet.ee/docs/haldus_asustus/maakond_shp.zip
---
# Elektrilevi katkestused
Rikkekaart - https://rikkekaart.elektrilevi.ee/  
Mõjutatud klientide aegrida (7 päeva) ning aktiivsete katkestuste tabeli allikad:
* [archive.org: rikkekaart.elektrilevi.ee/geoserver-api/content/*](https://web.archive.org/web/*/https://rikkekaart.elektrilevi.ee/geoserver-api/content/*)
# ERR uudiseallikad
Raadiouudised transkriptsiooniga - https://arhiiv.err.ee/audio/uudised  
Arhiivi otsingunäide - https://arhiiv.err.ee/otsi?phrase=torm&type=audio&sortOption=accuracy&page=1&limit=20&timeRange=all&includeTranscription=true&category=uudised&year=2023&transcription=torm