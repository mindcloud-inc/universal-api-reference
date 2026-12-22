# Lob: Lookup US ZIP Code



```
POST https://connect.mindcloud.co/v2/universal/apps/lob/actions/lookup-uszip-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lob `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lob/actions/lookup-uszip-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "zipCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lob/actions/lookup-uszip-code/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "zipCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `zipCode` | string | yes | 5-digit US ZIP code to look up. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cities": [
        {}
      ],
      "id": "string",
      "object": "string",
      "zip_code": "string",
      "zip_code_type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cities` | array<object> |  |
| `id` | string |  |
| `object` | string |  |
| `zip_code` | string |  |
| `zip_code_type` | string |  |

## Native endpoint

Through the native Lob API, this operation is `POST /us_zip_lookups` (base URL `https://api.lob.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-uszip-code.md) for the provider-specific parameters and requirements.

