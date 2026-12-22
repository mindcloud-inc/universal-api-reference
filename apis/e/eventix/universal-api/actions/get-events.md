# Eventix: Get Events

Retrieves events from Eventix.

```
POST https://connect.mindcloud.co/v2/universal/apps/eventix/actions/get-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eventix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventix/actions/get-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": "normal"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eventix/actions/get-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "type": "normal"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | list<string> | yes | How to handle archived or dated events. Use normal for active events, past for past events, and upcoming for future events. One of: `0`, `1`, `2`, `3`, `4`. Default: `normal`. Example: `normal`. |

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

Through the native Eventix API, this operation is `GET /3.0.0/event/:type` (base URL `https://api.weeztix.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-events.md) for the provider-specific parameters and requirements.

