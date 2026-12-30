<p align="center"><img src="assets/banner.svg" width="100%" alt="hydroserver.waterrights.utah.gov: 3,946 API endpoints for AI agents. agentpopulation.com."></p>

# hydroserver.waterrights.utah.gov API endpoints

**3,946 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/hydroserver_waterrights_utah_gov_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 3,946.

Selection rule: rows of one service, `hydroserver.waterrights.utah.gov` (https://hydroserver.waterrights.utah.gov); rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-25 and 2026-12-25 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/hydroserver_waterrights_utah_gov_API_Endpoints_AgentPopulation_part01.csv.gz` | 3,946 |
| `data/hydroserver_waterrights_utah_gov_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/hydroserver_waterrights_utah_gov_API_Services_AgentPopulation.csv` | 1 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| hydroserver.waterrights.utah.gov | hydroserver.waterrights.utah.gov | 3,946 |

## Examples

- [Thing: Burnt Fork - Beaver Meadows Reservoir Release - 9613 (BURNT FORK, Storage](https://hydroserver.waterrights.utah.gov/api/sensorthings/v1.1/Things%28'019edb5f-1f6d-7cda-97a6-096974739f5f'%29?$expand=Datastreams%28$top=5%29) · hydroserver.waterrights.utah.gov · 2026-12-25
- [Thing: USGS South FK Ogden R BL Causey Res NR Huntsville, UT - 11324 (see descri](https://hydroserver.waterrights.utah.gov/api/sensorthings/v1.1/Things%28'01a01638-b76e-75a2-8dd2-d964b2ca5505'%29?$expand=Datastreams%28$top=5%29) · hydroserver.waterrights.utah.gov · 2026-12-25
- [Thing: Newcastle/ Bar V Farm Bar V North West Well (flood zone) SW corner of NBV](https://hydroserver.waterrights.utah.gov/api/sensorthings/v1.1/Things%28'57f63c52-5943-4fac-afbe-c3ac734450a5'%29?$expand=Datastreams%28$top=5%29) · hydroserver.waterrights.utah.gov · 2026-12-25
- [Datastream observations: Mean daily discharge (cfs) - provisional (Actual interv](https://hydroserver.waterrights.utah.gov/api/sensorthings/v1.1/Datastreams%28'019f4db6-92bc-7a1b-a2ee-f7bdb62af0a7'%29/Observations?$top=5&$orderby=phenomenonTime%20desc) · hydroserver.waterrights.utah.gov · 2026-12-25
- [Datastream observations: Mean daily discharge (cfs) - provisional (Datastream fo](https://hydroserver.waterrights.utah.gov/api/sensorthings/v1.1/Datastreams%28'01a01643-6da2-7db9-bca0-3955b10b3138'%29/Observations?$top=5&$orderby=phenomenonTime%20desc) · hydroserver.waterrights.utah.gov · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 3,946.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
