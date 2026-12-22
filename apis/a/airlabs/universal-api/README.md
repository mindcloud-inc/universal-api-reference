# <img src="https://images.mindcloud.co/apps/icons/airlabs-icon_1777668648698.png" alt="Airlabs logo" width="28" height="28"> Airlabs: Universal API

Aviation data API for real-time flights, schedules, flight details, airports, airlines, routes, fleets, countries, time zones, tax codes, nearby airport lookup, and destination suggestions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/airlabs/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://airlabs.co/
- **Vendor API docs:** https://airlabs.co/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Ping Airlabs](actions/ping-airlabs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airlabs/actions/ping-airlabs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Aircraft

| Action | Operation | Description |
| --- | --- | --- |
| [List Aircraft Fleets](actions/list-aircraft-fleets.md) | read | Retrieves airline fleet data from Airlabs. |

### Airline

| Action | Operation | Description |
| --- | --- | --- |
| [List Airlines](actions/list-airlines.md) | read | Retrieves airline database records from Airlabs. |

### Airport

| Action | Operation | Description |
| --- | --- | --- |
| [List Airports](actions/list-airports.md) | read | Retrieves airport database records from Airlabs. |

### Api Status

| Action | Operation | Description |
| --- | --- | --- |
| [Ping Airlabs](actions/ping-airlabs.md) | read | Retrieves API status details from Airlabs. |

### City

| Action | Operation | Description |
| --- | --- | --- |
| [List Cities](actions/list-cities.md) | read | Retrieves city database records from Airlabs. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves country database records from Airlabs. |

### Destination Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Suggest Destinations](actions/suggest-destinations.md) | read | Finds destination suggestions in Airlabs by search query. |

### Flight

| Action | Operation | Description |
| --- | --- | --- |
| [Get Flight Information](actions/get-flight-information.md) | read | Retrieves current flight information from Airlabs. |
| [List Real-Time Flights](actions/list-real-time-flights.md) | read | Retrieves real-time flight data from Airlabs. |

### Flight Alert Listener

| Action | Operation | Description |
| --- | --- | --- |
| [Create Flight Alert Listener](actions/create-flight-alert-listener.md) | create | Creates a flight alert listener in Airlabs. |
| [Delete Flight Alert Listener](actions/delete-flight-alert-listener.md) | delete | Deletes a flight alert listener from Airlabs. |
| [List Flight Alert Listeners](actions/list-flight-alert-listeners.md) | read | Retrieves flight alert listeners from Airlabs. |

### Flight Alert Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [List Flight Alert Webhook History](actions/list-flight-alert-webhook-history.md) | read | Retrieves flight alert webhook history from Airlabs. |

### Flight Route

| Action | Operation | Description |
| --- | --- | --- |
| [List Routes](actions/list-routes.md) | read | Retrieves airline route data from Airlabs. |

### Flight Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [List Flight Schedules](actions/list-flight-schedules.md) | read | Retrieves upcoming flight schedules from Airlabs. |

### Nearby Airport

| Action | Operation | Description |
| --- | --- | --- |
| [Find Nearby Airports](actions/find-nearby-airports.md) | read | Finds nearby airports in Airlabs by coordinates. |

### Tax Code

| Action | Operation | Description |
| --- | --- | --- |
| [List Tax Codes](actions/list-tax-codes.md) | read | Retrieves airline tax codes from Airlabs. |

### Time Zone

| Action | Operation | Description |
| --- | --- | --- |
| [List Time Zones](actions/list-time-zones.md) | read | Retrieves time zone records from Airlabs. |

