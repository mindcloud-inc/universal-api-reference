# Amiibo API: List Amiibo Series



```
POST https://connect.mindcloud.co/v2/universal/apps/amiiboAPI/actions/list-amiibo-series/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Amiibo API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amiiboAPI/actions/list-amiibo-series/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/amiiboAPI/actions/list-amiibo-series/run', {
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
| `name` | string | no | Optional series name filter. |
| `sort` | string | no | Comma-separated source-defined fields: key or name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amiibo": [
        {
          "key": "string",
          "name": "Ava Chen"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amiibo` | array<object> | Native AmiiboAPI metadata envelope. |
| `amiibo[].key` | string | Hexadecimal metadata key. |
| `amiibo[].name` | string | Metadata name. |

## Native endpoint

Through the native Amiibo API API, this operation is `GET /api/amiiboseries/` (base URL `https://amiiboapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-amiibo-series.md) for the provider-specific parameters and requirements.

