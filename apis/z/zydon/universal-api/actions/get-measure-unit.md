# Zydon: Get Measure Unit

Retrieves measure unit details from Zydon.

```
POST https://connect.mindcloud.co/v2/universal/apps/zydon/actions/get-measure-unit/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zydon `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zydon/actions/get-measure-unit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zydon/actions/get-measure-unit/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "abbreviation": "string",
      "active": true,
      "description": "string",
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `abbreviation` | string | Unit abbreviation. |
| `active` | boolean | Whether the measure unit is active. |
| `description` | string | Unit description. |
| `id` | string | Measure unit identifier. |

## Native endpoint

Through the native Zydon API, this operation is `GET /measure-units/{id}` (base URL `https://api.zydon.com.br/api/sales`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-measure-unit.md) for the provider-specific parameters and requirements.

