# Transport for London: Get Line Status By Mode

Retrieves line status for modes in Transport for London.

```
POST https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/line-status-by-mode/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Transport for London `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/line-status-by-mode/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "modes": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/transportForLondon/actions/line-status-by-mode/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "modes": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `modes` | string | yes | Comma-separated mode names, such as tube,dlr,bus. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `detail` | boolean | no | Set to true to include details of disruptions causing line status. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "lineStatuses": [
        {}
      ],
      "modeName": "Ava Chen",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `lineStatuses` | array<object> |  |
| `modeName` | string |  |
| `name` | string |  |

## Native endpoint

Through the native Transport for London API, this operation is `GET /Line/Mode/:modes/Status` (base URL `https://api.tfl.gov.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/line-status-by-mode.md) for the provider-specific parameters and requirements.

