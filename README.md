# Chile — OpenStreetMap places and cities

The named places and the cities of **Chile** (CL), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 130,596 places in 12 part(s) of this repository
- 29,132 cities, towns, villages and hamlets in 3 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **47 cities**, **245 towns** and 28,840 smaller settlements, 29,132 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Angol | city | -37.7988 | -72.7086 |
| Antofagasta | city | -23.6464 | -70.3980 |
| Arica | city | -18.4785 | -70.3211 |
| Calama | city | -22.4624 | -68.9272 |
| Castro | city | -42.4824 | -73.7643 |
| Cauquenes | city | -35.9671 | -72.3154 |
| Chillán | city | -36.6067 | -72.1033 |
| Colina | city | -33.2025 | -70.6749 |
| Concepción | city | -36.8271 | -73.0502 |
| Constitución | city | -35.3318 | -72.4119 |
| Copiapó | city | -27.3665 | -70.3323 |
| Coquimbo | city | -29.9532 | -71.3380 |
| Coronel | city | -37.0165 | -73.1562 |
| Coyhaique | city | -45.5712 | -72.0685 |
| Curicó | city | -34.9854 | -71.2394 |
| Illapel | city | -31.6327 | -71.1683 |
| Iquique | city | -20.2141 | -70.1525 |
| La Ligua | city | -32.4496 | -71.2317 |
| La Serena | city | -29.9027 | -71.2520 |
| Lebu | city | -37.6102 | -73.6560 |
| Linares | city | -35.8453 | -71.5977 |
| Los Andes | city | -32.8337 | -70.5982 |
| Los Ángeles | city | -37.4708 | -72.3517 |
| Melipilla | city | -33.6855 | -71.2146 |
| Osorno | city | -40.5737 | -73.1358 |
| Ovalle | city | -30.6031 | -71.2030 |
| Puerto Aysén | city | -45.4068 | -72.6977 |
| Puerto Montt | city | -41.4718 | -72.9396 |
| Puerto Natales | city | -51.7262 | -72.5060 |
| Punta Arenas | city | -53.1626 | -70.9078 |
| Quillota | city | -32.8800 | -71.2474 |
| Quilpué | city | -33.0498 | -71.4415 |
| Rancagua | city | -34.1702 | -70.7407 |
| San Antonio | city | -33.5809 | -71.6132 |
| San Felipe | city | -32.7507 | -70.7253 |
| San Fernando | city | -34.5838 | -70.9891 |
| San Pedro de la Paz | city | -36.8414 | -73.1040 |
| Santiago | city | -33.4377 | -70.6511 |
| Talca | city | -35.4265 | -71.6660 |
| Talcahuano | city | -36.7145 | -73.1141 |
| Temuco | city | -38.7359 | -72.5905 |
| Tocopilla | city | -22.0887 | -70.1961 |
| Valdivia | city | -39.8141 | -73.2460 |
| Vallenar | city | -28.5750 | -70.7616 |
| Valparaíso | city | -33.0459 | -71.6197 |
| Villa Alemana | city | -33.0442 | -71.3726 |
| Viña del Mar | city | -33.0245 | -71.5518 |
| Achao | town | -42.4710 | -73.4881 |
| Alerce | town | -41.3942 | -72.9146 |
| Algarrobo | town | -33.3692 | -71.6680 |
| Alto Hospicio | town | -20.2701 | -70.1009 |
| Alto Jahuel | town | -33.7320 | -70.6843 |
| Ancud | town | -41.8682 | -73.8287 |
| Andacollo | town | -30.2322 | -71.0848 |
| Antuco | town | -37.3300 | -71.6792 |
| Arauco | town | -37.2463 | -73.3176 |
| Batuco | town | -33.2300 | -70.8085 |
| Bollenar | town | -33.5697 | -71.2120 |
| Buin | town | -33.7320 | -70.7420 |
| Bulnes | town | -36.7422 | -72.2987 |

The other 232 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
