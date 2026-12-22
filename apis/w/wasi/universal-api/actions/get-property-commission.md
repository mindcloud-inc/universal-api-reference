# Wasi: Get Property Commission

Retrieves a property's commission details from Wasi.

```
POST https://connect.mindcloud.co/v2/universal/apps/wasi/actions/get-property-commission/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wasi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wasi/actions/get-property-commission/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "property_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wasi/actions/get-property-commission/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "property_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `property_id` | number | yes | Wasi property ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "commission": 1,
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
| `code` | string | Provider error code when present. |
| `commission` | number | Commission value when Wasi returns it. |
| `message` | string | Provider message when the property cannot be resolved. |
| `status` | string | Wasi operation status. |

## Native endpoint

Through the native Wasi API, this operation is `GET /property/get-commission/:id_property` (base URL `https://api.wasi.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-property-commission.md) for the provider-specific parameters and requirements.

