# SurveySparrow: List Webhooks

Retrieves all webhooks from SurveySparrow.

```
POST https://connect.mindcloud.co/v2/universal/apps/surveySparrow/actions/list-webhooks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SurveySparrow `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/surveySparrow/actions/list-webhooks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/surveySparrow/actions/list-webhooks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `surveyId` | number | no | ID of the survey |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "disabled": true,
      "event_type": "string",
      "headers": [
        {}
      ],
      "http_method": "string",
      "id": 1,
      "name": "Ava Chen",
      "object_type": "string",
      "properties": {},
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `disabled` | boolean |  |
| `event_type` | string |  |
| `headers` | array<object> |  |
| `http_method` | string |  |
| `id` | number |  |
| `name` | string |  |
| `object_type` | string |  |
| `properties` | object |  |
| `url` | string |  |

## Native endpoint

Through the native SurveySparrow API, this operation is `GET /webhooks` (base URL `https://api.surveysparrow.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-webhooks.md) for the provider-specific parameters and requirements.

