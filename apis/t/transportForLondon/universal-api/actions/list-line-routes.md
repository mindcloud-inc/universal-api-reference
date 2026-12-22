# Transport for London: List Line Routes

Retrieves line routes from Transport for London.

```
POST https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/list-line-routes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Transport for London `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/list-line-routes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/list-line-routes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `serviceTypes` | string | no | Optional comma-separated service types. TfL supports Regular and Night. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "modeName": "Ava Chen",
      "name": "Ava Chen",
      "routeSections": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `modeName` | string |  |
| `name` | string |  |
| `routeSections` | array<object> |  |

## Native endpoint

Through the native Transport for London API, this operation is `GET /Line/Route` (base URL `https://api.tfl.gov.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-line-routes.md) for the provider-specific parameters and requirements.

