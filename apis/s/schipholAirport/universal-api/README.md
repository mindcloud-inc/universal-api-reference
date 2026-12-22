# <img src="https://images.mindcloud.co/apps/icons/favicon-nationalize-io-48x48_1777546332879.png" alt="Schiphol Airport logo" width="28" height="28"> Schiphol Airport: Universal API

Access Amsterdam Airport Schiphol public flight information, including flights, airlines, aircraft types, destinations, and flight status data from the Public Flight API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/schipholAirport/latest
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.schiphol.nl/en/developer-center/
- **Vendor API docs:** https://developer.schiphol.nl/apis/flight-api/v4/quickstarts

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Flights](actions/list-flights.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/schipholAirport/actions/list-flights/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Aircraft Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Aircraft Types](actions/list-aircraft-types.md) | read | Retrieves aircraft types from Schiphol Airport. |

### Airline

| Action | Operation | Description |
| --- | --- | --- |
| [Get Airline](actions/get-airline.md) | read | Retrieves an airline from Schiphol Airport by IATA or ICAO code. |
| [List Airlines](actions/list-airlines.md) | read | Retrieves a list of airlines from Schiphol Airport. |

### Destination

| Action | Operation | Description |
| --- | --- | --- |
| [Get Destination](actions/get-destination.md) | read | Retrieves a destination from Schiphol Airport by IATA code. |
| [List Destinations](actions/list-destinations.md) | read | Retrieves a list of destinations from Schiphol Airport. |

### Flight

| Action | Operation | Description |
| --- | --- | --- |
| [Get Flight](actions/get-flight.md) | read | Retrieves a flight from Schiphol Airport by flight ID. |
| [List Flights](actions/list-flights.md) | read | Retrieves flights from Schiphol Airport for a specific date. |

### Flight Id

| Action | Operation | Description |
| --- | --- | --- |
| [List Flight IDs](actions/list-flight-ids.md) | read | Retrieves flight IDs from Schiphol Airport by datetime range. |

