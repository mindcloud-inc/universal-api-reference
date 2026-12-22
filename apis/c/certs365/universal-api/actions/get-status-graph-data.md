# Certs 365: Get Status Graph Data

Retrieves monthly status graph data from Certs 365.

```
POST https://connect.mindcloud.co/v2/universal/apps/certs365/actions/get-status-graph-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Certs 365 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/certs365/actions/get-status-graph-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "month": 1,
    "year": 1,
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/certs365/actions/get-status-graph-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "month": 1,
      "year": 1,
      "email": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `month` | number | yes | Month to retrieve status graph data for. |
| `year` | number | yes | Year to retrieve status graph data for. |
| `email` | string | yes | Issuer email address. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": 1,
      "message": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | number |  |
| `message` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Certs 365 API, this operation is `GET /api/get-status-graph-data/{month}/{year}/{email}` (base URL `https://api1.certs365.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-status-graph-data.md) for the provider-specific parameters and requirements.

