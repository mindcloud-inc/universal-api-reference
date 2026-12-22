# Lob: Bulk Verify US Addresses



```
POST https://connect.mindcloud.co/v2/universal/apps/lob/actions/bulk-verify-us-addresses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lob `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lob/actions/bulk-verify-us-addresses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "addresses[]": [
      {}
    ],
    "addresses[].primaryLine": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lob/actions/bulk-verify-us-addresses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "addresses[]": [{}],
      "addresses[].primaryLine": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `addresses[]` | array<object> | yes | An array of up to 20 US verification objects. |
| `addresses[].primaryLine` | string | yes | The primary delivery line for each address. |
| `addresses[].city` | string | no | The city for each address. Required when ZIP Code is not provided. |
| `addresses[].state` | string | no | The state for each address. Required when ZIP Code is not provided. |
| `addresses[].zipCode` | string | no | The ZIP code for each address. Can be used instead of City and State. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addresses": [
        {}
      ],
      "errors": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addresses` | array<object> |  |
| `errors` | boolean |  |

## Native endpoint

Through the native Lob API, this operation is `POST /bulk/us_verifications` (base URL `https://api.lob.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/bulk-verify-us-addresses.md) for the provider-specific parameters and requirements.

