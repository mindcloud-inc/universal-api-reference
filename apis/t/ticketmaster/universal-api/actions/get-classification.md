# Ticketmaster: Get Classification

Retrieves details for a specific classification from Ticketmaster.

```
POST https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/get-classification/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ticketmaster `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/get-classification/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/get-classification/run', {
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
| `id` | string | yes | The unique identifier for the classification. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "family": true,
      "genre": {
        "id": "string",
        "name": "Ava Chen"
      },
      "segment": {
        "id": "string",
        "name": "Ava Chen"
      },
      "type": {
        "id": "string",
        "name": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `family` | boolean |  |
| `genre` | object |  |
| `genre.id` | string |  |
| `genre.name` | string |  |
| `segment` | object |  |
| `segment.id` | string |  |
| `segment.name` | string |  |
| `type` | object |  |
| `type.id` | string |  |
| `type.name` | string |  |

## Native endpoint

Through the native Ticketmaster API, this operation is `GET /discovery/v2/classifications/:id` (base URL `https://app.ticketmaster.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-classification.md) for the provider-specific parameters and requirements.

