# Eventix: Retrieve the Location of an EventDate

Retrieves the location of an Eventix event date.

```
POST https://connect.mindcloud.co/v2/universal/apps/eventix/actions/get-event-date-specific-location/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eventix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventix/actions/get-event-date-specific-location/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "guid": "eventdate-guid"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eventix/actions/get-event-date-specific-location/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "guid": "eventdate-guid"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `guid` | string | yes | The guid of the EventDate. Example: `eventdate-guid`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "capacity": 1,
      "company_id": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "deleted_at": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "guid": "string",
      "latitude": 1,
      "longitude": 1,
      "name": "Ava Chen",
      "parent_guid": "string",
      "public": true,
      "seated": true,
      "seats_chart_key": "string",
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `capacity` | number |  |
| `company_id` | string |  |
| `created_at` | date |  |
| `deleted_at` | date |  |
| `description` | string |  |
| `guid` | string |  |
| `latitude` | number |  |
| `longitude` | number |  |
| `name` | string |  |
| `parent_guid` | string |  |
| `public` | boolean |  |
| `seated` | boolean |  |
| `seats_chart_key` | string |  |
| `updated_at` | date |  |

## Native endpoint

Through the native Eventix API, this operation is `GET /3.0.0/eventdate/:guid/location` (base URL `https://api.weeztix.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event-date-specific-location.md) for the provider-specific parameters and requirements.

