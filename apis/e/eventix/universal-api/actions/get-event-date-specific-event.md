# Eventix: Retrieve the Event of an EventDate

Retrieves the parent event of an Eventix event date.

```
POST https://connect.mindcloud.co/v2/universal/apps/eventix/actions/get-event-date-specific-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eventix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventix/actions/get-event-date-specific-event/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eventix/actions/get-event-date-specific-event/run', {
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
      "auto-prune": true,
      "category": "string",
      "company_id": "string",
      "currency": "string",
      "description": "string",
      "guid": "string",
      "locale": "string",
      "location": {},
      "location_id": "string",
      "name": "Ava Chen",
      "retrievable_after": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "subcategories": [
        "string"
      ],
      "type": "string",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `auto-prune` | boolean |  |
| `category` | string |  |
| `company_id` | string |  |
| `currency` | string |  |
| `description` | string |  |
| `guid` | string |  |
| `locale` | string |  |
| `location` | object |  |
| `location_id` | string |  |
| `name` | string |  |
| `retrievable_after` | date |  |
| `status` | string |  |
| `subcategories` | array<string> |  |
| `type` | string |  |
| `website` | string |  |

## Native endpoint

Through the native Eventix API, this operation is `GET /3.0.0/eventdate/:guid/event` (base URL `https://api.weeztix.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event-date-specific-event.md) for the provider-specific parameters and requirements.

