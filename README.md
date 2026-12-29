<p align="center"><img src="assets/banner.svg" width="100%" alt="Emergency services: 13,446 API endpoints for AI agents. agentpopulation.com."></p>

# Emergency services API endpoints

**13,446 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 2,601 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Emergency_services_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 13,446.

Selection rule: rows whose title contains one of these words: `emergency, evacuation, shelter, shelters, ems`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Emergency_services_API_Endpoints_AgentPopulation_part01.csv.gz` | 13,446 |
| `data/Emergency_services_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Emergency_services_API_Services_AgentPopulation.csv` | 2,601 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| www.umweltkarten-niedersachsen.de | www.umweltkarten-niedersachsen.de | 272 |
| ArcGIS organization d0aKoUP6SrSc9Otp | services-eu1.arcgis.com | 251 |
| ArcGIS organization b3fMqPOmotX6SV4k | services.arcgis.com | 191 |
| data.austintexas.gov | data.austintexas.gov | 174 |
| ArcGIS organization S1CsUOA0hPmVW39L | services1.arcgis.com | 172 |
| ArcGIS organization tuaF829zGxPzrij9 | services9.arcgis.com | 137 |
| ArcGIS organization 2hkgSaFLPcil5qfg | services4.arcgis.com | 133 |
| malegislature.gov | malegislature.gov | 129 |
| data.cityofnewyork.us | data.cityofnewyork.us | 121 |
| ArcGIS organization MVdIMZHV7qpWV5sa | services4.arcgis.com | 113 |

## Examples

- [2015-2016 EMS Satisfaction](https://austintexas-op-beta.demo.socrata.com/resource/bwtd-mv82.json?$limit=5) · austintexas-op-beta.demo.socrata.com · 2026-12-16
- [Nakivale CBI Shelters - Nov 2026](https://services8.arcgis.com/ZYTSrIkIlHsch5ft/arcgis/rest/services/Nakivale_CBI_Shelters_-_Nov_2026/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Every Shelter (ArcGIS Online) · 2026-12-17
- [BRUNNEN Emergency Brunnen 2019](https://services-eu1.arcgis.com/d0aKoUP6SrSc9Otp/arcgis/rest/services/G1_14_lab1_dpfister_astuder_FS26/FeatureServer/1/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization d0aKoUP6SrSc9Otp · 2026-12-19
- [Emergency Response Form results](https://services5.arcgis.com/2ukn26wMEzoCxUbs/arcgis/rest/services/survey123_1a79ab31e0f04ffc85a238ca70e11eb1_results/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Esri Myanmar Demo Site 1 (ArcGIS Online) · 2026-12-20
- [Hosted/Points\_of\_Interest / Emergency Service Areas](https://gis.allegancounty.org/server/rest/services/Hosted/Points_of_Interest/FeatureServer/48/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · gis.allegancounty.org · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 13,008, xml 208, csv 170, geojson 60.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
