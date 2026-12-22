# Awesome NSW Open Data [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A hand-picked guide to open data about New South Wales, Australia: what each dataset contains, what format it comes in, and what to watch out for.

[Data.NSW](https://data.nsw.gov.au), the main state catalogue, lists about 17,200 records. Around 10,700 of them are PDFs with no data file attached. This list skips to the datasets you can actually use, and links straight to them.

Links and coverage were last checked in **December 2026**. Found something broken or missing? [Open an issue or a pull request](CONTRIBUTING.md).

## Contents

- [Find data by question](#find-data-by-question)
- [How to read this list](#how-to-read-this-list)
- [Try it now](#try-it-now)
- [Portals](#portals)
- [Transport](#transport): [timetables and live feeds](#timetables-and-live-feeds) · [trips and performance](#trips-and-performance) · [roads and driving](#roads-and-driving) · [boating](#boating)
- [Property and planning](#property-and-planning): [sales and land values](#sales-and-land-values) · [rent and housing](#rent-and-housing) · [development and zoning](#development-and-zoning) · [land and registers](#land-and-registers)
- [Crime and justice](#crime-and-justice)
- [Fines, gambling and food safety](#fines-gambling-and-food-safety)
- [Health](#health)
- [Environment](#environment): [air and water](#air-and-water) · [fire and flood](#fire-and-flood) · [climate and energy](#climate-and-energy) · [nature and pollution](#nature-and-pollution)
- [Education](#education)
- [People and government](#people-and-government)
- [Maps and addresses](#maps-and-addresses)
- [Stuck in PDFs](#stuck-in-pdfs)

## Find data by question

| I want to know… | Start with |
|---|---|
| What did homes on my street sell for? | [Property sales](#sales-and-land-values) |
| What is rent like in this postcode? | [Rental bond lodgements](#rent-and-housing) |
| What is being built near me? | [Development applications API](#development-and-zoning) |
| How much crime is there in my suburb? | [Crime by suburb](#crime-and-justice) |
| Where is my bus right now? | [Realtime vehicle positions](#timetables-and-live-feeds) |
| Where do crashes happen? | [NSW crash data](#roads-and-driving) |
| Who has the cheapest petrol? | [FuelCheck](#roads-and-driving) |
| How much do poker machines take in my area? | [Gaming machine reports](#fines-gambling-and-food-safety) |
| Which speed cameras catch the most drivers? | [Revenue NSW fines data](#fines-gambling-and-food-safety) |
| How long are the waits at my hospital? | [BHI healthcare data](#health) |
| Is it safe to swim today? | [Beachwatch](#air-and-water) |
| What is the air like right now? | [Air Quality API](#air-and-water) |
| Where are the fires? | [RFS current incidents](#fire-and-flood) |
| What did my MP say about it? | [Hansard API](#people-and-government) |
| What were the top baby names in 1985? | [Popular baby names](#people-and-government) |

## How to read this list

Every table has the same four columns. **Updates** shows how often the data is refreshed or, where that isn't clear, the period it covers.

| Label | Meaning |
|---|---|
| 🔑 | Needs a free API key |
| 🌐 | View or search online only, with no bulk download |
| ⚠️ | Old, partial or restricted. Read the description before relying on it |

**Licences:** most datasets are Creative Commons Attribution (CC BY), but not all. Check the dataset page before you publish or sell anything built on one.

**Abbreviations:** LGA is a local government area (a council). SA2 and SA3 are Australian Bureau of Statistics (ABS) areas, roughly a suburb and a group of suburbs. GTFS is the standard format for public transport timetables, and GTFS-R is its live version.

## Try it now

None of these need a key:

```sh
# Current bush fires and other RFS incidents, as GeoJSON
curl https://www.rfs.nsw.gov.au/feeds/majorIncidents.json

# Pollution forecast and latest water quality for every Beachwatch site, as GeoJSON
curl https://api.beachwatch.nsw.gov.au/public/sites/geojson

# Development applications lodged with a council since a given date
curl https://api.apps1.nsw.gov.au/eplanning/data/v0/OnlineDA \
  -H 'PageSize: 10' -H 'PageNumber: 1' \
  -H 'filters: {"filters":{"CouncilName":["Blacktown City Council"],"LodgementDateFrom":"2026-12-01"}}'

# Search Data.NSW for datasets that include a CSV
curl 'https://data.nsw.gov.au/data/api/3/action/package_search?q=rainfall&fq=res_format:CSV'
```

## Portals

Search these when the list below doesn't have what you need. Data.NSW also indexes most of what is in SEED, Transport and Planning, so the counts overlap.

| Portal | Best for | Size | Access |
|---|---|---|---|
| [Data.NSW](https://data.nsw.gov.au) | Searching across every agency and many councils | 17,200 records, mostly PDFs | Web, CKAN API |
| [SEED](https://datasets.seed.nsw.gov.au) | Environment, land, water and wildlife | 7,000 records, about half with data files | Web, CKAN API, map services |
| [Transport Open Data Hub](https://opendata.transport.nsw.gov.au) | Public transport, roads and boating | 231 datasets | Web, CKAN API, live APIs 🔑 |
| [Planning Portal open data](https://www.planningportal.nsw.gov.au/opendata/dataset/) | Zoning and planning controls | 219 datasets | Web, CKAN API, map services |
| [API.NSW](https://api.nsw.gov.au) | Fuel prices, water, and licence and register checks | - | APIs 🔑 |
| [Spatial Collaboration Portal](https://portal.spatial.nsw.gov.au) | Base maps, boundaries and imagery | - | Web, map services |
| [NSW Flood Data Portal](https://flooddata.ses.nsw.gov.au) | Council flood studies and models | About 3,000 datasets, 1,300 public | Web |
| [City of Sydney Data Hub](https://data.cityofsydney.nsw.gov.au/) | Street-level inner-city data, such as trees and bike parking | - | Web, downloads |

## Transport

Most Transport Open Data Hub files download without a login. The live APIs need a [free account and key](https://opendata.transport.nsw.gov.au) 🔑.

### Timetables and live feeds

Trains, metro and the Inner West Light Rail moved to version 2 of the live feeds. Buses, ferries, other light rail and regional services are still on version 1, so most apps need both.

| Dataset | What you get | Format | Updates |
|---|---|---|---|
| [Complete timetables](https://opendata.transport.nsw.gov.au/data/dataset/timetables-complete-gtfs) | Timetables, stops and route shapes for every operator | GTFS | Daily |
| [Complete timetables (TransXChange)](https://opendata.transport.nsw.gov.au/data/dataset/timetables-complete-transxchange) | The same timetables in TransXChange format | XML | Daily |
| Vehicle positions: [v1](https://opendata.transport.nsw.gov.au/data/dataset/public-transport-realtime-vehicle-positions), [v2](https://opendata.transport.nsw.gov.au/data/dataset/public-transport-realtime-vehicle-positions-v2) | Where each vehicle is now | GTFS-R API 🔑 | Live |
| Trip updates: [v1](https://opendata.transport.nsw.gov.au/data/dataset/public-transport-realtime-trip-update), [v2](https://opendata.transport.nsw.gov.au/data/dataset/public-transport-realtime-trip-update-v2) | Delays, changed stops and replacement vehicles | GTFS-R API 🔑 | Live |
| [Service alerts](https://opendata.transport.nsw.gov.au/data/dataset/public-transport-realtime-alerts-v2) | Disruptions by stop, trip or line, for all modes | GTFS-R API 🔑 | Live |
| [Trip Planner APIs](https://opendata.transport.nsw.gov.au/data/dataset/trip-planner-apis) | Stop search, route planning, departure boards, alerts and nearby stops | JSON API 🔑 | Live |
| [Car park API](https://opendata.transport.nsw.gov.au/data/dataset/car-park-api) | Live and past occupancy at Park&Ride car parks | JSON API 🔑 | Live |
| [Station facilities](https://opendata.transport.nsw.gov.au/data/dataset/public-transport-location-facilities-and-operators) | Facilities at stations, wharves and interchanges, plus operator contacts | CSV | Dec 2026 |
| Past timetables and live data: [API](https://opendata.transport.nsw.gov.au/data/dataset/historical-gtfs-and-gtfs-realtime), [bundles](https://opendata.transport.nsw.gov.au/data/dataset/historical-gtfs-bundles-and-timetables) | Archived feeds for studying punctuality over time | GTFS, GTFS-R 🔑 | Archive |

### Trips and performance

| Dataset | What you get | Format | Updates |
|---|---|---|---|
| [Opal trips, all modes](https://opendata.transport.nsw.gov.au/data/dataset/opal-trips-all-modes) | Monthly trips by mode and card type. The counting method changed in July 2024, so compare across that date with care | CSV | Monthly |
| [Opal tap data](https://opendata.transport.nsw.gov.au/data/dataset/opal-patronage) | Tap-ons and tap-offs around major centres since January 2020 | File browser | Every 15 minutes for the past two days, then every four days |
| [Station entries and exits](https://opendata.transport.nsw.gov.au/data/dataset/train-station-entries-and-exits-data) | Monthly use of each train, metro and light rail station and ferry wharf | CSV, XLSX | Monthly |
| How full services were: [rail](https://opendata.transport.nsw.gov.au/data/dataset/roam-rail-opal-assignment-model), [bus](https://opendata.transport.nsw.gov.au/data/dataset/boam-bus-opal-assignment-model), [ferry](https://opendata.transport.nsw.gov.au/data/dataset/foam-ferry-opal-assignment-model), [light rail](https://opendata.transport.nsw.gov.au/data/dataset/loam-light-rail-opal-assignment-model) | Estimated occupancy of individual services. Starts in July 2019 for rail, January 2020 for bus and May 2021 for light rail | File browser | Ongoing |
| [Bus on-time running](https://opendata.transport.nsw.gov.au/data/dataset/buses-on-time-running) | Punctuality by Sydney and outer metropolitan bus contract since 2010 | XLSX | Monthly |
| [Bus service performance](https://opendata.transport.nsw.gov.au/data/dataset/greater-sydney-outer-metropolitan-bus-service-performance-data) | Cancellations, untracked trips, complaints and on-time running by contract | XLSX | Monthly |
| [Fare compliance survey](https://opendata.transport.nsw.gov.au/data/dataset/fare-compliance-survey-results-data) | Fare evasion rates and lost revenue since 2012 | CSV | Twice a year |
| [Household Travel Survey](https://opendata.transport.nsw.gov.au/data/dataset/household-travel-survey) | How and why people travel in Greater Sydney, the Illawarra and the Hunter, by region and LGA | XLSX | Yearly, latest 2025-26 |

### Roads and driving

| Dataset | What you get | Format | Updates |
|---|---|---|---|
| [FuelCheck price history](https://data.nsw.gov.au/data/dataset/fuel-check) | Fuel prices at NSW service stations since August 2016 | CSV, XLSX | Monthly |
| [Fuel API](https://api.nsw.gov.au/Product/Index/22) | Current prices at more than 2,500 service stations. The free tier allows 2,500 calls a month | JSON API 🔑 | Live |
| [NSW crash data](https://opendata.transport.nsw.gov.au/data/dataset/nsw-crash-data) | Location, conditions, vehicles and injuries for each recorded crash. Releases cover rolling five-year periods, from 2016-2020 to 2021-2025 | XLSX | Yearly |
| [Live traffic hazards](https://opendata.transport.nsw.gov.au/data/dataset/live-traffic-hazards) | Incidents, roadworks, floods, fires and major events, with coordinates | GeoJSON API 🔑 | Live |
| [Live traffic cameras](https://opendata.transport.nsw.gov.au/data/dataset/live-traffic-cameras) | Camera locations and links to the current images | GeoJSON API 🔑 | Live |
| [Historical traffic API](https://opendata.transport.nsw.gov.au/data/dataset/historical-traffic-api) | Traffic incidents from the past three months | API 🔑 | Rolling |
| [Traffic volume counts](https://opendata.transport.nsw.gov.au/data/dataset/nsw-roads-traffic-volume-counts-api) ⚠️ | Hourly and yearly vehicle counts by station since 2006. Transport warns of data quality and sensor problems | API 🔑, CSV | Ongoing |
| [Speed zones](https://opendata.transport.nsw.gov.au/data/dataset/speed-zones) | Speed limits across NSW, including school zones | CSV, JSON, KML, Shapefile | Dec 2026 |
| [Speed cameras](https://opendata.transport.nsw.gov.au/data/dataset/nsw-speed-cameras) ⚠️ | Fixed, red-light and mobile camera locations. Not updated since 2023 | CSV, XLSX | Aug 2023 |
| [Traffic lights](https://opendata.transport.nsw.gov.au/data/dataset/traffic-lights-location) | Location of traffic lights in NSW | CSV | Jun 2026 |
| [EV charging locations](https://opendata.transport.nsw.gov.au/data/dataset/ev-charging-locations) | Current and planned chargers, with plug types and power | CSV | Oct 2026 |
| [Toll Calculator API](https://opendata.transport.nsw.gov.au/data/dataset/toll-calculator-api) | Estimated tolls for a trip | JSON API 🔑 | Live |
| [Vehicle registrations](https://opendata.transport.nsw.gov.au/data/dataset/transport-nsw-vehicle-registration-statistics) | Registered vehicles by month, including usage and age | ZIP | Monthly |
| [Animal vehicle strikes](https://opendata.transport.nsw.gov.au/data/dataset/animal-vehicle-strike) | Where animals have been hit by vehicles since 2021 | XLSX, geodatabase | Dec 2026 |
| [Clearways](https://opendata.transport.nsw.gov.au/data/dataset/nsw-clearways) ⚠️ | Clearways, bus lanes and transit lanes in the Sydney region. Current to 2018 and may be incomplete | Shapefile | 2018 |
| [Road travel times](https://opendata.transport.nsw.gov.au/data/dataset/historic-roads-travel-time-data-ttds) ⚠️ | GPS travel data for four weeks in 2016 and two months in 2017 | Download | 2016-2017 |

### Boating

[Boat ramps](https://opendata.transport.nsw.gov.au/data/dataset/maritime-nsw-boat-ramps), [public moorings](https://opendata.transport.nsw.gov.au/data/dataset/maritime-nsw-public-mooring), [public wharves](https://opendata.transport.nsw.gov.au/data/dataset/maritime-nsw-public-wharf), [coastal bars](https://opendata.transport.nsw.gov.au/data/dataset/maritime-nsw-coastal-bar), [shallow water](https://opendata.transport.nsw.gov.au/data/dataset/maritime-shallow-water-area), [speed zones](https://opendata.transport.nsw.gov.au/data/dataset/maritime-speed-zone), [no-wash zones](https://opendata.transport.nsw.gov.au/data/dataset/maritime-no-wash-zone), [towing restrictions](https://opendata.transport.nsw.gov.au/data/dataset/maritime-no-towing-zone), [navigation aids](https://opendata.transport.nsw.gov.au/data/dataset/maritime-nsw-aid-navigation) and [web cameras](https://opendata.transport.nsw.gov.au/data/dataset/maritime-web-camera). All come as CSV, GeoJSON, KML and Shapefile.

<sub>[Back to contents](#contents)</sub>

## Property and planning

### Sales and land values

| Dataset | What you get | Format | Updates |
|---|---|---|---|
| [Property sales](https://valuation.property.nsw.gov.au/embed/propertySalesInformation) | Address, price, date, zoning and land area for NSW property sales since 1990. See the [guide to the file format](https://www.nsw.gov.au/housing-and-construction/land-values-nsw/resource-library/property-sales-data-guide) | ZIP of `.DAT` files | Weekly |
| [nswpropertysalesdata.com](https://nswpropertysalesdata.com) | The past six years of those sales in one cleaned-up file. Run by a volunteer, so check the update date | CSV | Varies |
| [Bulk land values](https://data.nsw.gov.au/data/dataset/http-www-valuergeneral-nsw-gov-au-land-value-summaries-lv-php) | Land value of every current property, by LGA, with up to five years of values. Available from July 2017 | CSV | Monthly |

### Rent and housing

| Dataset | What you get | Format | Updates |
|---|---|---|---|
| [Rental bonds](https://www.nsw.gov.au/housing-and-construction/rental-forms-surveys-and-data/rental-bond-data) | Each bond lodged, with postcode, weekly rent, dwelling type and bedrooms. Refunds and total bonds held are published too | XLSX | Monthly |
| [Rent and Sales Report](https://dcj.nsw.gov.au/about-us/families-and-communities-statistics/housing-rent-and-sales.html) | Median rents and sale prices by LGA and postcode | Dashboard, XLSX | Quarterly |
| [Social housing waiting list](https://dcj.nsw.gov.au/about-us/families-and-communities-statistics/social-housing-waiting-list-data.html) | Households waiting and median waiting times | Dashboard 🌐 | Ongoing |

### Development and zoning

| Dataset | What you get | Format | Updates |
|---|---|---|---|
| [Development applications (DA) API](https://www.planningportal.nsw.gov.au/opendata/dataset/online-da-data-api) | Applications lodged on the Planning Portal since January 2019. Councils had to use it from July 2021, so earlier data has gaps | JSON API, no key | Live |
| [Complying development (CDC) API](https://www.planningportal.nsw.gov.au/opendata/dataset/online-cdc-data-api) | Fast-track building approvals, with the same coverage | JSON API, no key | Live |
| [Zoning](https://www.planningportal.nsw.gov.au/opendata/dataset/environment-planning-instrument-local-environmental-plan-land-zoning) | What each piece of land can be used for | Map services | Ongoing |
| [Other planning controls](https://www.planningportal.nsw.gov.au/opendata/dataset/) | More than 40 layers, including building height, floor space ratio, lot size, heritage and acid sulfate soils | Map services | Ongoing |
| [Planning Portal map](https://www.planningportal.nsw.gov.au/spatialviewer) | The planning rules that apply to any address | Interactive map 🌐 | Ongoing |

### Land and registers

| Dataset | What you get | Format | Updates |
|---|---|---|---|
| [NSW cadastre](https://data.nsw.gov.au/data/dataset/spatial-services-nsw-cadastre) | The boundary of every land parcel | ArcGIS REST | Ongoing |
| [NSW land tenure](https://data.nsw.gov.au/data/dataset/nsw-land-tenure) | Who holds or manages land across the state, including Crown land | Geodatabase | Dec 2024 edition |
| [State Heritage Register](https://datasets.seed.nsw.gov.au/dataset/state-heritage-register-curtilages1c5ee) | Boundaries of state heritage items | Shapefile, ArcGIS REST | Nov 2026 |
| [Notified contaminated sites](https://www.epa.nsw.gov.au/Your-environment/Contaminated-land/notified-and-regulated-contaminated-land/list-of-notified-sites) | Sites reported to the EPA as possibly contaminated, and whether they are regulated | XLSX, PDF | Latest Jul 2026 |
| [Strata search](https://www.nsw.gov.au/housing-and-construction/strata/strata-search) | Plan number, address, registration date and lots for a strata scheme | Search 🌐 | Ongoing |

<sub>[Back to contents](#contents)</sub>

## Crime and justice

Most of this comes from the Bureau of Crime Statistics and Research (BOCSAR). It counts 62 types of offence, and most series start in 1995. See [all BOCSAR open datasets](https://bocsar.nsw.gov.au/statistics-dashboards/open-datasets.html).

| Dataset | What you get | Format | Updates |
|---|---|---|---|
| [Crime by suburb](https://bocsarblob.blob.core.windows.net/bocsar-open-data/SuburbData.zip) (direct download) | Monthly incidents by suburb and offence since 1995. Unzips to 436 MB | CSV | Quarterly |
| [Crime by postcode](https://bocsarblob.blob.core.windows.net/bocsar-open-data/PostcodeData.zip) (direct download) | The same counts by postcode | CSV | Yearly |
| [Crime by LGA and statewide](https://bocsar.nsw.gov.au/statistics-dashboards/open-datasets/criminal-offences-data.html) | Monthly incidents since 1995 | XLSX | Quarterly |
| [Daily incidents](https://bocsar.nsw.gov.au/statistics-dashboards/open-datasets/daily-incident-data.html) | Incidents by day | XLSX | Ongoing |
| [LGA rankings](https://bocsar.nsw.gov.au/statistics-dashboards/open-datasets/local-area-rankings.html) | Crime rates compared across councils | XLSX | Ongoing |
| [LGA crime tables](https://bocsar.nsw.gov.au/statistics-dashboards/open-datasets/local-area-datasets.html) | One workbook per council: incidents, offenders and victims | XLSX | Ongoing |
| [Crime trends](https://bocsar.nsw.gov.au/statistics-dashboards/open-datasets/trend-data-files.html) | Long-term trends, already calculated | XLSX | Quarterly |
| [Hotspot maps](https://bocsar.nsw.gov.au/statistics-dashboards/open-datasets/hotspot-maps---data.html) | Where selected offences concentrate | Spatial data | Ongoing |
| [Alleged offenders](https://bocsar.nsw.gov.au/statistics-dashboards/open-datasets/alleged-offender-dataset.html) | Demographics of alleged offenders by offence | XLSX | Ongoing |
| [Custody](https://bocsar.nsw.gov.au/statistics-dashboards/open-datasets/custody-data.html) | Prison population by age, sex, Aboriginality and legal status | XLSX | Ongoing |

Dashboards and topic pages:

- [Crime Mapping Tool](https://crimetool.bocsar.nsw.gov.au/) - maps and graphs by area and offence 🌐
- [Policing Activity Tool](https://policingactivitytool.bocsar.nsw.gov.au/) - person, strip and vehicle searches, move-on directions, and bail and AVO checks 🌐
- [Courts and sentencing](https://bocsar.nsw.gov.au/statistics-dashboards/court-and-sentencing.html), [bail](https://bocsar.nsw.gov.au/topic-areas/bail.html), [reoffending](https://bocsar.nsw.gov.au/topic-areas/re-offending.html), [domestic violence](https://bocsar.nsw.gov.au/topic-areas/domestic-violence.html) and [apprehended violence orders](https://bocsar.nsw.gov.au/topic-areas/apprehended-violence-orders.html)
- [ABS Corrective Services](https://www.abs.gov.au/statistics/people/crime-and-justice/corrective-services-australia/latest-release) - quarterly prisoner numbers, for comparing NSW with other states

<sub>[Back to contents](#contents)</sub>

## Fines, gambling and food safety

| Dataset | What you get | Format | Updates |
|---|---|---|---|
| [Revenue NSW fines data](https://www.revenue.nsw.gov.au/help-centre/resources-library/statistics) | Separate files for speed and red-light cameras, parking, mobile phones, seat belts, food safety and more, plus a full penalty notice file for each financial year | XLSX | Ongoing, latest 2026-27 |
| [Speeding fines by offender postcode](https://opendata.transport.nsw.gov.au/data/dataset/data-on-speeding-fines-offender-s-postcode) ⚠️ | One-off freedom of information release covering 2014 and 2015 | Download | 2014-2015 |
| [Gaming machine reports](https://www.nsw.gov.au/business-and-economy/liquor-and-gaming/gaming/gaming-machine-data-reports) | Poker machine profit, tax and machine numbers by LGA, plus venue rankings. Players lost about $2.5 billion in the latest quarter: [clubs](https://www.nsw.gov.au/business-and-economy/liquor-and-gaming/gaming/gaming-machine-data-reports/clubs-gaming-machine-reports) $1.36 billion (June-August 2026) and [hotels](https://www.nsw.gov.au/business-and-economy/liquor-and-gaming/gaming/gaming-machine-data-reports/hotels-gaming-machine-reports) $1.13 billion (July-September 2026) | XLSX | Quarterly |
| [Licensed premises](https://www.nsw.gov.au/business-and-economy/liquor-and-gaming/gaming/gaming-machine-data-reports/licensed-premises-data) | Every liquor licence: address, licensee, trading hours and number of poker machines | XLSX | Monthly |
| [Food safety "name and shame" registers](https://www.foodauthority.nsw.gov.au/offences) | Businesses fined or prosecuted under food safety laws | Web pages 🌐 | Ongoing |
| [Scores on Doors](https://www.foodauthority.nsw.gov.au/retail/food-regulation-partnership/scores-doors/participating-councils) | Which councils give restaurants hygiene ratings. There is no combined list of the ratings themselves | Web page 🌐 | Yearly |
| [EPA public registers](https://www.epa.nsw.gov.au/Licensing-and-Regulation/Public-registers) | Pollution licences, penalty notices, enforceable undertakings and prosecutions | Search 🌐 | Ongoing |

<sub>[Back to contents](#contents)</sub>

## Health

| Dataset | What you get | Format | Updates |
|---|---|---|---|
| [BHI healthcare data](https://data.nsw.gov.au/data/dataset/downloadable-data) | Emergency, ambulance, elective surgery and admitted patient results since 2010, from the Bureau of Health Information (BHI) | XLSX | Quarterly |
| [BHI Data Portal](https://www.bhi.nsw.gov.au/data-portal) | The same measures by hospital, health district and local ambulance area | Dashboard | Quarterly |
| [Emergency department waits](https://www.emergencywait.health.nsw.gov.au/) | Current estimated waits at major hospitals. No official archive is published here | Web page 🌐 | Live |
| [HealthStats NSW](https://www.healthstats.nsw.gov.au/) | Population health indicators such as smoking, obesity and hospitalisations, by area and group | Dashboard, downloads | Ongoing |
| [Notifiable diseases](https://www.health.nsw.gov.au/Infectious/Pages/data.aspx) | Case numbers for each notifiable condition | Dashboards 🌐 | Ongoing |
| [Mosquitoes and arbovirus](https://data.nsw.gov.au/data/dataset/arbovirus-data) | Mosquito trap counts since 1984, virus detections, sentinel chickens, rainfall and temperature. See the [overview](https://data.nsw.gov.au/insights/arbovirus) | CSV | Ongoing |
| [Cancer Statistics NSW](https://www.cancer.nsw.gov.au/research-and-data/cancer-data-and-statistics/data-available-now/cancer-statistics-nsw) | Incidence, mortality and survival by cancer type, sex, age and area | Dashboard | Ongoing |
| COVID-19 archive: [cases by location](https://data.nsw.gov.au/data/dataset/covid-19-cases-by-location), [cases by age](https://data.nsw.gov.au/data/dataset/nsw-covid-19-cases-by-age-range), [exposure sites](https://data.nsw.gov.au/data/dataset/nsw-covid-19-case-locations), [tests by location](https://data.nsw.gov.au/data/dataset/nsw-covid-19-tests-by-location) | Pandemic-era case and testing data. No longer updated | CSV | Ended Oct 2023 or earlier |

<sub>[Back to contents](#contents)</sub>

## Environment

### Air and water

| Dataset | What you get | Format | Updates |
|---|---|---|---|
| [Air Quality API](https://data.airquality.nsw.gov.au/docs/index.html) | Hourly pollutant and weather readings from the monitoring network since 1994 | JSON API, no key | Hourly |
| [Air quality download](https://www.airquality.nsw.gov.au/air-quality-data-services/data-download-facility) | The same data without writing code | Download | Hourly |
| [Beachwatch API](https://api.beachwatch.nsw.gov.au/public/sites/geojson) | Pollution forecast and latest water quality rating for more than 240 swimming sites. See the [dataset page](https://data.nsw.gov.au/data/dataset/beachwatch) | GeoJSON, no key | Daily |
| [WaterNSW real-time data](https://realtimedata.waternsw.com.au) | River, dam and groundwater readings | Web, downloads | Live |
| [WaterInsights API](https://api.nsw.gov.au/Product/Index/26) | Surface water and groundwater readings, plus water licences and usage | API 🔑 | Ongoing |
| [SharkSmart](https://www.sharksmart.nsw.gov.au) | Shark detections and the state's shark management programs | Web, app 🌐 | Live |

### Fire and flood

| Dataset | What you get | Format | Updates |
|---|---|---|---|
| [RFS current incidents](https://data.nsw.gov.au/data/dataset/nsw-rural-fire-service-current-incidents-feed) | Fires and other Rural Fire Service incidents, with location and alert level. [Direct link](https://www.rfs.nsw.gov.au/feeds/majorIncidents.json) | GeoJSON, GeoRSS, CAP | Every 30 minutes |
| [Fire danger ratings](https://data.nsw.gov.au/data/dataset/fire-danger-ratings-and-total-fire-ban-feed) | Today's and tomorrow's rating and total fire bans by district. [Direct link](https://www.rfs.nsw.gov.au/feeds/fdrToban.xml) | XML | Daily |
| [Bush fire prone land](https://data.nsw.gov.au/data/dataset/bush-fire-prone-land) | Land where bush fire planning rules apply | Shapefile, WFS | Oct 2026 |
| [Fire extent and severity](https://datasets.seed.nsw.gov.au/dataset/fire-extent-and-severity-mapping-fesm) | How badly each area burned, from satellite images. Each fire year has its own download | ArcGIS REST, ZIP | Ongoing |
| [Fire history](https://datasets.seed.nsw.gov.au/dataset/fire-history-wildfires-and-prescribed-burns-1e8b6) | Final boundaries of past wildfires and prescribed burns | ZIP, WMS, WFS | Dec 2026 |
| [NSW Flood Data Portal](https://flooddata.ses.nsw.gov.au) | Flood studies, maps and models from councils and agencies. The best source for local flood data | Mixed | Ongoing |
| [Flood planning layer](https://datasets.seed.nsw.gov.au/dataset/epi-flood) ⚠️ | Statewide flood planning areas. Councils took over flood mapping in July 2021, so check with them too | Map services | Partial since 2021 |

### Climate and energy

| Dataset | What you get | Format | Updates |
|---|---|---|---|
| [NARCliM2.0 climate projections](https://datasets.seed.nsw.gov.au/dataset/climate-change-in-nsw) | Projected temperature, rainfall, hot days and fire weather at 4 km resolution | GeoTIFF | Aug 2026 |
| [Tree canopy](https://datasets.seed.nsw.gov.au/dataset/greater-sydney-region-tree-canopy-202425) ⚠️ | Tree cover across Greater Sydney. The licence bars commercial use and adapted versions | Spatial data, XLSX | 2024-25 |
| [Heat vulnerability index](https://datasets.seed.nsw.gov.au/dataset/2022-heat-vulnerability-index-for-the-greater-sydney-region) | Which Greater Sydney neighbourhoods are most at risk from heat | GeoPackage, XLSX | 2022 |
| [NEMWeb](https://nemweb.com.au/Reports/Current/) | Raw electricity market data from the national market operator (AEMO). NSW is region `NSW1` | CSV | Every 5 minutes |
| [Open Electricity](https://openelectricity.org.au/) | The same market data made easier to use, with charts and an [API](https://docs.openelectricity.org.au/) | Web, API | Live |
| [Solar installations by postcode](https://cer.gov.au/markets/reports-and-data/small-scale-installation-postcode-data) | Small-scale solar systems and capacity | CSV | Monthly |

### Nature and pollution

| Dataset | What you get | Format | Updates |
|---|---|---|---|
| [BioNet species sightings](https://datasets.seed.nsw.gov.au/dataset/nsw-bionet-species-sightings-data-collection8a9c4) | More than 17 million plant and animal records | [OData API](https://data.bionet.nsw.gov.au/biosvcapp/odata/), ArcGIS REST | Ongoing |
| [Threatened species profiles](https://www.environment.nsw.gov.au/topics/animals-and-plants/biodiversity/nsw-bionet/about-bionet-atlas/threatened-biodiversity-profiles) | Habitat, threats and recovery actions for listed species | Web pages, [API](https://www.environment.nsw.gov.au/topics/animals-and-plants/biodiversity/nsw-bionet/web-services) | Ongoing |
| [State Vegetation Type Map](https://datasets.seed.nsw.gov.au/dataset/nsw-state-vegetation-type-map) | Native vegetation across NSW | ZIP, map services | Periodic |
| [Koala Habitat Information Base](https://datasets.seed.nsw.gov.au/dataset/koala-habitat-information-base) | Koala habitat, likelihood and preferred trees. Start with the technical guide | Spatial data | 2019 |
| [National parks and reserves](https://datasets.seed.nsw.gov.au/dataset/nsw-national-parks-and-wildlife-service-npws-estate3f9e7) | Boundaries of all land managed by the National Parks and Wildlife Service | ZIP, KML, WMS, WFS | Quarterly |
| [National Pollutant Inventory](https://data.gov.au/data/dataset/npi) | Toxic emissions reported by industrial sites. Covers all of Australia, so filter to NSW | CSV, XLSX, GeoJSON | Yearly |

<sub>[Back to contents](#contents)</sub>

## Education

| Dataset | What you get | Format | Updates |
|---|---|---|---|
| [NSW public schools](https://data.nsw.gov.au/data/dataset/nsw-education-nsw-public-schools-master-dataset) | Every government school: location, type, enrolments, electorate and contact details | CSV, JSON | Ongoing |
| [School enrolments over time](https://data.nsw.gov.au/data/dataset/nsw-education-nsw-government-school-enrolments-data-tables) | Government school enrolments. Head counts by school start in 2004, and some tables go back to 1848 | XLSX | Yearly |
| [School incident reports](https://data.nsw.gov.au/data/dataset/nsw-education-incident-reports-nsw-government-schools) | Incidents in public schools by category since 2012 | CSV, PDF | Yearly |
| [Smart and Skilled](https://data.nsw.gov.au/data/dataset/nsw-education-smart-and-skilled) | People starting and finishing subsidised vocational training since 2015 | XLSX | Ongoing |
| [Apprentices and trainees](https://data.nsw.gov.au/data/dataset/nsw-education-apprenticeship-and-traineeship) | Contracts approved, completed and in training since 2015 | XLSX | Ongoing |
| [Childcare registers](https://www.acecqa.gov.au/resources/national-registers) | Every approved childcare service and its quality rating. Covers all of Australia | Search, downloads | Ongoing |
| [My School](https://myschool.edu.au) | NAPLAN results, attendance and finances for each school | Web pages 🌐 | Yearly |

<sub>[Back to contents](#contents)</sub>

## People and government

| Dataset | What you get | Format | Updates |
|---|---|---|---|
| [Popular baby names](https://data.nsw.gov.au/data/dataset/popular-baby-names-from-1952) | The most popular names each year from 1952 to 2025 | CSV | Yearly |
| [Births, deaths and marriages](https://data.nsw.gov.au/data/dataset/bdm-data) | Monthly registrations since 2015 | CSV | Monthly |
| [Population projections](https://www.planning.nsw.gov.au/data-and-resources/population-projections/explore-the-data) | Expected population to 2041 by LGA and SA2 | XLSX | Nov 2024 |
| [ABS Data by Region](https://dbr.abs.gov.au/) | Population, income, housing and jobs for any area. For bulk access, use the [ABS Data API](https://data.api.abs.gov.au/rest/dataflow/ABS/ALL?detail=allstubs) | Web, API | Ongoing |
| [NSW Budget open data](https://www.nsw.gov.au/business-and-economy/nsw-budget/2026-27-budget-papers/open-data) | Financial statements, economic data and performance measures | XLSX | Yearly, latest 2026-27 |
| [Hansard API](https://www.parliament.nsw.gov.au/parliamentary-business/hansard/hansard-api) | What was said in Parliament since September 1991, by date, member or bill. Unofficial [documentation](https://parliament-api-docs.readthedocs.io/en/latest/new-south-wales/) | JSON, XML and PDF API, no key | Sitting days |
| [Election results](https://pastvtr.elections.nsw.gov.au/) | State results since 2011 and council results since 2008 | Web pages | Each election |
| [Government contracts and tenders](https://buy.nsw.gov.au/notices/search) | Contract awards, tenders and procurement plans | Search 🌐 | Ongoing |
| [SIRA open data](https://www.sira.nsw.gov.au/open-data-schemes) | Green slip (CTP), workers compensation and home building insurance claims | Dashboards | Ongoing |
| [Convict indexes](https://data.nsw.gov.au/data/dataset/convict-indexes) | Tickets of leave, pardons, certificates of freedom and bank accounts | CSV | 2015 |

<sub>[Back to contents](#contents)</sub>

## Maps and addresses

| Dataset | What you get | Format | Updates |
|---|---|---|---|
| [G-NAF](https://data.gov.au/data/dataset/geocoded-national-address-file-g-naf) | Coordinates for 15.9 million Australian addresses. The licence restricts using it to send mail | PSV | Quarterly |
| [NSW foundation spatial data](https://www.nsw.gov.au/environment-land-and-water/spatial-data-and-mapping/foundation-spatial-data-framework) | About 300 datasets across 10 themes, including boundaries, transport, water, elevation and place names | Map services | Ongoing |
| [SIX Maps services](https://maps.six.nsw.gov.au/arcgis/rest/services/public) | Ready-to-use base map, cadastre, boundary and elevation layers | ArcGIS REST | Ongoing |
| [ELVIS](https://elevation.fsdf.org.au) | Elevation models and LiDAR point clouds | GeoTIFF, LAS | Ongoing |
| [Historical aerial photos](https://portal.spatial.nsw.gov.au/portal/apps/webappviewer/index.html?id=f7c215b873864d44bccddda8075238cb) | Aerial photos from 1930 to 2005, free to download at 600 dpi | Images | Archive |
| [NSW Seamless Geology](https://data.nsw.gov.au/data/dataset/nsw-seamless-geology) | Geological map of the whole state | WMS, WFS, download | Ongoing |
| [Spatial Digital Twin](https://portal.spatial.nsw.gov.au/explorer/index.html) | 3D view that combines many of these layers | Interactive map 🌐 | Ongoing |

<sub>[Back to contents](#contents)</sub>

## Stuck in PDFs

This information is public, but someone has to extract it before it can be analysed. Turning any of these into a clean, open dataset would make a good project.

| Source | What's inside | Published |
|---|---|---|
| [Dog attacks and pound data](https://www.olg.nsw.gov.au/pets/nsw-pet-registry/pet-control/report-a-dog-attack-and-view-pound-data-reports) | Attacks reported by councils, and animals taken by pounds | Quarterly |
| [Respiratory surveillance reports](https://www.health.nsw.gov.au/Infectious/covid-19/Pages/reports.aspx) | COVID-19, influenza and RSV activity | Weekly |
| [Childhood immunisation](https://www.health.nsw.gov.au/immunisation/Documents/coverage-by-lhd.pdf) | Share of children fully immunised, by health district and age | Quarterly |
| [Seclusion and restraint](https://www.bhi.nsw.gov.au/BHI_reports/healthcare_quarterly/Apr-Jun2024) | How often mental health units used seclusion and restraint, by hospital. The latest issue we found covers April-June 2024 | Quarterly |
| [Shark nets](https://www.sharksmart.nsw.gov.au/shark-nets) | What was caught in the nets, including other marine life | Yearly |
| [Recreational fishing survey](https://www.dpi.nsw.gov.au/fishing/recreational/resources/recreational-fishing-survey) | Estimated catch by species | Every few years, latest 2023-24 |
| [ICAC investigation reports](https://www.icac.nsw.gov.au/investigations/investigation-process/investigation-reports) | Findings of corruption investigations | As completed |
| [NSW Crime Commission reports](https://www.crimecommission.nsw.gov.au/publications/annual-report) | Organised crime and confiscated assets | Yearly |
| [TAFE NSW annual reports](https://www.tafensw.edu.au/about/corporate/annual-reports) | Enrolments and completions | Yearly |
| [Hansard before 1991](https://www.parliament.nsw.gov.au/hansard) | Scanned records of older parliamentary debates | Archive |

<sub>[Back to contents](#contents)</sub>

## Contributing

New datasets, corrections and fixed links are all welcome. Please read the [contributing guide](CONTRIBUTING.md) first.

## Licence

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

This list is in the public domain under [CC0](LICENSE). The datasets it links to have their own licences.
