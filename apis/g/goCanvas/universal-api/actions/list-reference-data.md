# GoCanvas: List Reference Data



```
POST https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/list-reference-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoCanvas `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/list-reference-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goCanvas/actions/list-reference-data/run', {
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
| `departmentId` | number | no | If omitted, GoCanvas returns reference data from the current user's default department. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "columnCount": 1,
      "departmentId": 1,
      "description": "string",
      "id": 1,
      "name": "Ava Chen",
      "type": "string",
      "useUserGroups": true,
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `columnCount` | number |  |
| `departmentId` | number |  |
| `description` | string |  |
| `id` | number |  |
| `name` | string |  |
| `type` | string |  |
| `useUserGroups` | boolean |  |
| `version` | number |  |

## Native endpoint

Through the native GoCanvas API, this operation is `GET /reference_data` (base URL `https://www.gocanvas.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-reference-data.md) for the provider-specific parameters and requirements.

