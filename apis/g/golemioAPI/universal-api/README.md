# <img src="https://images.mindcloud.co/apps/icons/golemio_1777325262312.png" alt="Golemio API logo" width="28" height="28"> Golemio API: Universal API

Access real-time and open data from the Golemio Prague Data Platform, including city infrastructure, mobility, parking, waste, environmental, and public-service datasets.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/golemioAPI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.golemio.cz/
- **Vendor API docs:** https://operator-ict.gitlab.io/golemio/documentation/en/open-data-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Parking Sources](actions/list-parking-sources.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/golemioAPI/actions/list-parking-sources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Air Quality Station

| Action | Operation | Description |
| --- | --- | --- |
| [List Air Quality Stations](actions/list-air-quality-stations.md) | read | Finds air quality stations in the Golemio API. |

### Air Quality Station History

| Action | Operation | Description |
| --- | --- | --- |
| [List Air Quality Station History](actions/list-air-quality-station-history.md) | read | Finds air quality station history in the Golemio API. |

### Bicycle Counter

| Action | Operation | Description |
| --- | --- | --- |
| [List Bicycle Counters](actions/list-bicycle-counters.md) | read | Finds bicycle counters in the Golemio API. |

### City District

| Action | Operation | Description |
| --- | --- | --- |
| [List City Districts](actions/list-city-districts.md) | read | Finds city districts in the Golemio API. |

### Garden

| Action | Operation | Description |
| --- | --- | --- |
| [List Gardens](actions/list-gardens.md) | read | Finds gardens in the Golemio API. |

### Medical Institution

| Action | Operation | Description |
| --- | --- | --- |
| [List Medical Institutions](actions/list-medical-institutions.md) | read | Finds medical institutions in the Golemio API. |

### Municipal Authority

| Action | Operation | Description |
| --- | --- | --- |
| [List Municipal Authorities](actions/list-municipal-authorities.md) | read | Finds municipal authorities in the Golemio API. |

### Municipal Library

| Action | Operation | Description |
| --- | --- | --- |
| [List Municipal Libraries](actions/list-municipal-libraries.md) | read | Finds municipal libraries in the Golemio API. |

### Municipal Police Station

| Action | Operation | Description |
| --- | --- | --- |
| [List Municipal Police Stations](actions/list-municipal-police-stations.md) | read | Finds municipal police stations in the Golemio API. |

### Parking Location

| Action | Operation | Description |
| --- | --- | --- |
| [List Parking Locations](actions/list-parking-locations.md) | read | Finds parking locations in the Golemio API. |

### Parking Machine

| Action | Operation | Description |
| --- | --- | --- |
| [List Parking Machines](actions/list-parking-machines.md) | read | Finds parking machines in the Golemio API. |

### Parking Measurement

| Action | Operation | Description |
| --- | --- | --- |
| [List Parking Measurements](actions/list-parking-measurements.md) | read | Finds parking measurements in the Golemio API. |

### Parking Source

| Action | Operation | Description |
| --- | --- | --- |
| [List Parking Sources](actions/list-parking-sources.md) | read | Finds parking sources in the Golemio API. |

### Parking Tariff

| Action | Operation | Description |
| --- | --- | --- |
| [List Parking Tariffs](actions/list-parking-tariffs.md) | read | Finds parking tariffs in the Golemio API. |

### Waste Collection Station

| Action | Operation | Description |
| --- | --- | --- |
| [List Waste Collection Stations](actions/list-waste-collection-stations.md) | read | Finds waste collection stations in the Golemio API. |

