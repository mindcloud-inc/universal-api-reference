# <img src="https://images.mindcloud.co/apps/icons/chicago-transit-authority_1776427644284.png" alt="Chicago Transit Authority logo" width="28" height="28"> Chicago Transit Authority: Universal API

Chicago Transit Authority developer app for official CTA Train Tracker, route status, and detailed service alerts APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/chicagoTransitAuthority/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.transitchicago.com/
- **Vendor API docs:** https://www.transitchicago.com/developers/default.aspx

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Train Arrivals by Station](actions/get-train-arrivals-by-station.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chicagoTransitAuthority/actions/get-train-arrivals-by-station/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mapId": "string"
  }
}'
```

## Actions (30)

### Alerts

| Action | Operation | Description |
| --- | --- | --- |
| [List Active Alerts](actions/list-active-alerts.md) | read | Retrieves active alerts in Chicago Transit Authority. |
| [List Active Route Alerts](actions/list-active-route-alerts.md) | read | Finds active alerts in Chicago Transit Authority by route ID. |
| [List Active Station Alerts](actions/list-active-station-alerts.md) | read | Finds active alerts in Chicago Transit Authority by station ID. |
| [List Active Unplanned Alerts](actions/list-active-unplanned-alerts.md) | read | Retrieves active unplanned alerts in Chicago Transit Authority. |
| [List Alerts by Route IDs](actions/list-alerts-by-route-ids.md) | read | Finds alerts in Chicago Transit Authority by route ID. |
| [List Alerts by Start Date](actions/list-alerts-by-start-date.md) | read | Finds alerts in Chicago Transit Authority by start date. |
| [List Alerts by Station IDs](actions/list-alerts-by-station-ids.md) | read | Finds alerts in Chicago Transit Authority by station ID. |
| [List Detailed Alerts](actions/list-detailed-alerts.md) | read | Retrieves detailed alerts in Chicago Transit Authority. |
| [List Non-Accessibility Alerts](actions/list-non-accessibility-alerts.md) | read | Retrieves non-accessibility alerts in Chicago Transit Authority. |
| [List Planned Route Alerts](actions/list-planned-route-alerts.md) | read | Finds planned alerts in Chicago Transit Authority by route ID. |
| [List Planned Station Alerts](actions/list-planned-station-alerts.md) | read | Finds planned alerts in Chicago Transit Authority by station ID. |
| [List Recent Alerts](actions/list-recent-alerts.md) | read | Retrieves recent alerts in Chicago Transit Authority. |
| [List Recent Route Alerts](actions/list-recent-route-alerts.md) | read | Finds recent alerts in Chicago Transit Authority by route ID. |
| [List Recent Station Alerts](actions/list-recent-station-alerts.md) | read | Finds recent alerts in Chicago Transit Authority by station ID. |
| [List Unplanned Alerts](actions/list-unplanned-alerts.md) | read | Retrieves unplanned alerts in Chicago Transit Authority. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Get Train Arrivals by Platform Stop](actions/get-train-arrivals-by-platform-stop.md) | read | Retrieves train arrival predictions in Chicago Transit Authority by platform stop. |
| [Get Train Arrivals by Platform Stop and Route](actions/get-train-arrivals-by-platform-stop-and-route.md) | read | Retrieves train arrival predictions in Chicago Transit Authority by platform stop and route. |
| [Get Train Arrivals by Platform Stop Limit](actions/get-train-arrivals-by-platform-stop-limit.md) | read | Retrieves limited train arrival predictions in Chicago Transit Authority by platform stop. |
| [Get Train Arrivals by Platform Stop Route Limit](actions/get-train-arrivals-by-platform-stop-route-limit.md) | read | Retrieves limited train arrival predictions in Chicago Transit Authority by platform stop and route. |
| [Get Train Arrivals by Station](actions/get-train-arrivals-by-station.md) | read | Retrieves train arrival predictions in Chicago Transit Authority by station. |
| [Get Train Arrivals by Station and Route](actions/get-train-arrivals-by-station-and-route.md) | read | Retrieves train arrival predictions in Chicago Transit Authority by station and route. |
| [Get Train Arrivals by Station Limit](actions/get-train-arrivals-by-station-limit.md) | read | Retrieves limited train arrival predictions in Chicago Transit Authority by station. |
| [Get Train Arrivals by Station Route Limit](actions/get-train-arrivals-by-station-route-limit.md) | read | Retrieves limited train arrival predictions in Chicago Transit Authority by station and route. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [Get Route Status by Route IDs](actions/get-route-status-by-route-ids.md) | read | Finds route statuses in Chicago Transit Authority by route ID. |
| [Get Station Status by Station IDs](actions/get-station-status-by-station-ids.md) | read | Finds station statuses in Chicago Transit Authority by station ID. |
| [List Bus Route Statuses](actions/list-bus-route-statuses.md) | read | Retrieves bus route statuses in Chicago Transit Authority. |
| [List Rail Route Statuses](actions/list-rail-route-statuses.md) | read | Retrieves rail route statuses in Chicago Transit Authority. |
| [List Route Statuses](actions/list-route-statuses.md) | read | Retrieves route statuses in Chicago Transit Authority. |
| [List Station Statuses](actions/list-station-statuses.md) | read | Retrieves station statuses in Chicago Transit Authority. |
| [List Systemwide Statuses](actions/list-systemwide-statuses.md) | read | Retrieves systemwide statuses in Chicago Transit Authority. |

