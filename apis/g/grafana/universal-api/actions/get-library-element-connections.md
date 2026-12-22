# Grafana: Get Library Element Connections

Retrieves library element connections from Grafana.

```
POST https://connect.mindcloud.co/v2/universal/apps/grafana/actions/get-library-element-connections/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Grafana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grafana/actions/get-library-element-connections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "libraryElementUid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grafana/actions/get-library-element-connections/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "libraryElementUid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `libraryElementUid` | string | yes | The library element UID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "connectionUid": "string",
      "id": 1,
      "kind": 1,
      "uid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `connectionUid` | string |  |
| `id` | number |  |
| `kind` | number |  |
| `uid` | string |  |

## Native endpoint

Through the native Grafana API, this operation is `GET /library-elements/:library_element_uid/connections/` (base URL `https://apps78aa.grafana.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-library-element-connections.md) for the provider-specific parameters and requirements.

