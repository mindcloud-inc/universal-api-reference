# <img src="https://images.mindcloud.co/apps/icons/bkk-icon_1777496277791.png" alt="BKK Futar logo" width="28" height="28"> BKK Futar: Universal API

Access planned and real-time public transportation data from BKK Futar for Budapest, including stops, arrivals, departures, schedules, vehicles, alerts, references, and bicycle rental stations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bKKFutar/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://opendata.bkk.hu/data-sources
- **Vendor API docs:** https://bkkfutar.docs.apiary.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Bicycle Rental Stations](actions/get-bicycle-rental-stations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bKKFutar/actions/get-bicycle-rental-stations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Alert Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Alerts](actions/search-alerts.md) | read | Finds active alerts in BKK Futar by search criteria. |

### Bicycle Rental Station

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bicycle Rental Stations](actions/get-bicycle-rental-stations.md) | read | Retrieves bicycle rental stations from BKK Futar. |

### Reference

| Action | Operation | Description |
| --- | --- | --- |
| [Get References](actions/get-references.md) | read | Retrieves ID-based references from BKK Futar. |

### Stop

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stops For Location](actions/get-stops-for-location.md) | read | Retrieves stops for a selected location, or all stops, in BKK Futar. |

### Stop Arrival And Departure

| Action | Operation | Description |
| --- | --- | --- |
| [Get Arrivals And Departures For Stop](actions/get-arrivals-and-departures-for-stop.md) | read | Retrieves arrivals and departures for a BKK Futar stop. |

### Stop Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Get Schedule For Stop](actions/get-schedule-for-stop.md) | read | Retrieves the schedule for a selected BKK Futar stop. |

### Vehicle

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vehicles For Stop](actions/get-vehicles-for-stop.md) | read | Retrieves vehicles on routes containing a selected BKK Futar stop. |

