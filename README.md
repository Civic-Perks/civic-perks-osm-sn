# Senegal — OpenStreetMap places and cities

The named places and the cities of **Senegal** (SN), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 42,563 places in 4 part(s) of this repository
- 9,958 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **24 cities**, **245 towns** and 9,689 smaller settlements, 9,958 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Bakel | city | 14.9050 | -12.4568 |
| Boghé بوغي | city | 16.5958 | -14.2596 |
| Dakar | city | 14.6934 | -17.4479 |
| Diourbel | city | 14.6546 | -16.2278 |
| Fatick | city | 14.3340 | -16.4042 |
| Guédiawaye | city | 14.7771 | -17.3901 |
| Kaffrine | city | 14.1020 | -15.5484 |
| Kaolack | city | 14.1388 | -16.0764 |
| Kaédi كيهيدي | city | 16.1524 | -13.5040 |
| Kolda | city | 12.8921 | -14.9401 |
| Louga | city | 15.6119 | -16.2233 |
| M'bour | city | 14.4207 | -16.9715 |
| Matam | city | 15.6566 | -13.2559 |
| Médina Gounass | city | 13.1389 | -13.7601 |
| Pikine | city | 14.7515 | -17.3964 |
| Richard-Toll | city | 16.4663 | -15.6884 |
| Rufisque | city | 14.7164 | -17.2738 |
| Saint-Louis | city | 16.0280 | -16.5049 |
| Tambacounda | city | 13.7693 | -13.6683 |
| Thiès | city | 14.7915 | -16.9256 |
| Thiès | city | 14.8255 | -17.0997 |
| Touba | city | 14.8646 | -15.8760 |
| Ziguinchor | city | 12.5635 | -16.2725 |
| روصو | city | 16.5132 | -15.8100 |
| Abene | town | 12.9981 | -16.7214 |
| Abissamaoune | town | 13.1234 | -13.6765 |
| Adéane | town | 12.6297 | -16.0167 |
| Aéré Lao | town | 16.4011 | -14.3224 |
| Baba Garage | town | 14.9417 | -16.4900 |
| Bababé بابابى | town | 16.3406 | -13.9481 |
| Bala | town | 14.0197 | -13.1659 |
| Bamba Thialène | town | 13.8076 | -14.6181 |
| Bambey | town | 14.6955 | -16.4493 |
| Bambylor | town | 14.8039 | -17.1840 |
| Bani Israël | town | 13.8293 | -12.8727 |
| Bargny | town | 14.6938 | -17.2297 |
| Batakokouta | town | 12.7705 | -12.2375 |
| Bignona | town | 12.8011 | -16.2290 |
| Birkelane | town | 14.1282 | -15.7469 |
| Bokhe | town | 14.7659 | -16.5957 |
| Bokiladji | town | 15.0578 | -12.7453 |
| Boulal | town | 15.3993 | -15.6620 |
| Bounkiling | town | 13.0409 | -15.6960 |
| Béttenty | town | 13.6903 | -16.6310 |
| Coki | town | 15.5060 | -15.9920 |
| Colobane | town | 14.6430 | -15.7081 |
| Coubalan | town | 12.6639 | -16.1710 |
| Dabo | town | 12.8773 | -14.4776 |
| Dagana | town | 16.5165 | -15.5068 |
| Dahra Djoloff | town | 15.3495 | -15.4810 |
| Darou Khoudoss | town | 15.1049 | -16.8686 |
| Darou Mousty | town | 15.0407 | -16.0482 |
| Darou Salam | town | 14.5533 | -16.1672 |
| Dawady | town | 14.1274 | -13.9682 |
| Dembakané | town | 15.0907 | -12.7009 |
| Diakhao | town | 14.4628 | -16.2903 |
| Dialacoto | town | 13.3173 | -13.2855 |
| Diamaguène-Sicap Mbao | town | 14.7561 | -17.3516 |
| Diamniadio | town | 14.7202 | -17.1842 |
| Diana | town | 13.5427 | -12.8635 |

The other 209 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
