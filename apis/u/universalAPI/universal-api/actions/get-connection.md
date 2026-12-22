# Universal API: Get Connection

Retrieves a connection from Universal API.

```
POST https://connect.mindcloud.co/v2/universal/apps/universalAPI/actions/get-connection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Universal API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/universalAPI/actions/get-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "universalApi": "string",
    "serviceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/universalAPI/actions/get-connection/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "universalApi": "string",
      "serviceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `universalApi` | string | yes | Unified API key such as hris, mdm, or distributors. |
| `serviceId` | string | yes | Connected service identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "serviceId": "string",
      "status": "string",
      "universalApi": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `serviceId` | string |  |
| `status` | string |  |
| `universalApi` | string |  |

## Native endpoint

Through the native Universal API API, this operation is `GET /api/connections/{universalApi}/{serviceId}` (base URL `https://api.prod.universalapi.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-connection.md) for the provider-specific parameters and requirements.

