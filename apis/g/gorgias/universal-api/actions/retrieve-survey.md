# Gorgias: Retrieve Survey

Retrieves a satisfaction survey from Gorgias.

```
POST https://connect.mindcloud.co/v2/universal/apps/gorgias/actions/retrieve-survey/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gorgias `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gorgias/actions/retrieve-survey/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gorgias/actions/retrieve-survey/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Survey ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "body_text": "string",
      "created_datetime": "string",
      "customer_id": 1,
      "id": 1,
      "meta": {},
      "score": 1,
      "scored_datetime": "string",
      "sent_datetime": "string",
      "should_send_datetime": "string",
      "ticket_id": 1,
      "uri": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `body_text` | string |  |
| `created_datetime` | string |  |
| `customer_id` | number |  |
| `id` | number |  |
| `meta` | object |  |
| `score` | number |  |
| `scored_datetime` | string |  |
| `sent_datetime` | string |  |
| `should_send_datetime` | string |  |
| `ticket_id` | number |  |
| `uri` | string |  |

## Native endpoint

Through the native Gorgias API, this operation is `GET /surveys/:id` (base URL `https://{{credentials.subdomain}}.gorgias.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-survey.md) for the provider-specific parameters and requirements.

