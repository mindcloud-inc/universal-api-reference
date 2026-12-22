# <img src="https://images.mindcloud.co/apps/icons/tfl-icon_1777672087444.png" alt="Transport for London logo" width="28" height="28"> Transport for London: Universal API

Access Transport for London open data, including live line status, journey planning, stop points, arrivals, roads, bike points, places, occupancy, and search data from the TfL Unified API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/transportForLondon/latest
- **Category:** Productivity / Scheduling
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://tfl.gov.uk
- **Vendor API docs:** https://api.tfl.gov.uk/swagger/ui/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Journey Modes](actions/journey-modes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/journey-modes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Arrival Prediction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Line Arrivals At Stop](actions/line-arrivals-at-stop.md) | read | Retrieves line arrivals at a stop in Transport for London. |
| [Get Stop Arrivals](actions/stop-arrivals.md) | read | Retrieves arrivals for a stop in Transport for London. |

### Bike Point

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bike Point](actions/bike-point.md) | read | Retrieves a bike point from Transport for London. |
| [List Bike Points](actions/bike-points.md) | read | Retrieves bike points from Transport for London. |

### Bike Point Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Bike Points](actions/search-bike-points.md) | read | Finds bike points in Transport for London by name. |

### Journey Mode

| Action | Operation | Description |
| --- | --- | --- |
| [List Journey Modes](actions/journey-modes.md) | read | Retrieves journey planner modes from Transport for London. |

### Journey Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Plan Journey](actions/plan-journey.md) | read | Plans a journey between locations in Transport for London. |

### Line

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lines By Mode](actions/lines-by-mode.md) | read | Retrieves lines for selected modes in Transport for London. |

### Line Disruption

| Action | Operation | Description |
| --- | --- | --- |
| [Get Line Disruptions](actions/line-disruptions.md) | read | Retrieves disruptions for selected lines in Transport for London. |

### Line Route

| Action | Operation | Description |
| --- | --- | --- |
| [List Line Routes](actions/list-line-routes.md) | read | Retrieves line routes from Transport for London. |

### Line Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Lines](actions/search-lines.md) | read | Finds lines or routes in Transport for London by query. |

### Line Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Line Status By IDs](actions/line-status-by-ids.md) | read | Retrieves line status for selected lines in Transport for London. |
| [Get Line Status By Mode](actions/line-status-by-mode.md) | read | Retrieves line status for modes in Transport for London. |

### Nearby Stop Points

| Action | Operation | Description |
| --- | --- | --- |
| [Find Nearby Stop Points](actions/nearby-stop-points.md) | read | Finds nearby stop points in Transport for London. |

### Road

| Action | Operation | Description |
| --- | --- | --- |
| [List Roads](actions/roads.md) | read | Retrieves roads managed by Transport for London. |

### Road Disruption

| Action | Operation | Description |
| --- | --- | --- |
| [Get Road Disruptions](actions/road-disruptions.md) | read | Retrieves road disruptions for selected roads in Transport for London. |

### Road Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Road Status](actions/road-status.md) | read | Retrieves road status for selected roads in Transport for London. |

### Route Sequence

| Action | Operation | Description |
| --- | --- | --- |
| [Get Line Route Sequence](actions/line-route-sequence.md) | read | Retrieves a line route sequence from Transport for London. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search TfL](actions/search-tfl.md) | read | Finds site results in Transport for London by query. |

### Stop Point

| Action | Operation | Description |
| --- | --- | --- |
| [List Line Stop Points](actions/line-stop-points.md) | read | Retrieves stop points served by a line in Transport for London. |
| [Get Stop Points By IDs](actions/stop-points-by-ids.md) | read | Retrieves stop points by ID from Transport for London. |

### Stop Point Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Stop Points](actions/search-stop-points.md) | read | Finds stop points in Transport for London by name or code. |

### Stop Points Response

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stop Points By Mode](actions/stop-points-by-mode.md) | read | Retrieves stop points for modes in Transport for London. |

