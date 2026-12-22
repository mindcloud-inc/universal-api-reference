# Implisense: Get Company Events

Retrieves company events from Implisense API.

```
POST https://connect.mindcloud.co/v2/universal/apps/implisenseAPI/actions/get-company-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Implisense `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/implisenseAPI/actions/get-company-events/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/implisenseAPI/actions/get-company-events/run', {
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
| `id` | string | yes | Implisense company identifier, for example DEVFCLQFW054. |
| `type` | string | no | Optional event type, such as BLOG or NEWS. |
| `category` | string | no | Optional event category code, such as MANAGEMENT_AND_TEAM. |
| `since` | string | no | Optional lower timestamp boundary for returned events. |
| `size` | number | no | Maximum number of events to return. Default: `10`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": {},
      "publisher": "string",
      "source": "string",
      "text": "string",
      "timestamp": 1,
      "title": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | object |  |
| `publisher` | string |  |
| `source` | string |  |
| `text` | string |  |
| `timestamp` | number |  |
| `title` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Implisense API, this operation is `GET /companies/:id/events` (base URL `https://german-company-data.p.rapidapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-events.md) for the provider-specific parameters and requirements.

