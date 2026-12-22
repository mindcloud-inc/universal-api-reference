# Grafana: Get Data Source By UID

Retrieves a data source from Grafana by UID.

```
POST https://connect.mindcloud.co/v2/universal/apps/grafana/actions/get-data-source-by-uid/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Grafana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grafana/actions/get-data-source-by-uid/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grafana/actions/get-data-source-by-uid/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uid` | string | yes | The data source UID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "isDefault": true,
      "name": "Ava Chen",
      "readOnly": true,
      "type": "string",
      "uid": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `isDefault` | boolean |  |
| `name` | string |  |
| `readOnly` | boolean |  |
| `type` | string |  |
| `uid` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Grafana API, this operation is `GET /datasources/uid/:uid` (base URL `https://apps78aa.grafana.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-data-source-by-uid.md) for the provider-specific parameters and requirements.

