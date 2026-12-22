# Momence: List Customers



```
POST https://connect.mindcloud.co/v2/universal/apps/momence/actions/list-customers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Momence `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/momence/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "page": "0",
    "pageSize": "10"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/momence/actions/list-customers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "page": "0",
      "pageSize": "10"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | string | yes | Zero-based page number. Default: `0`. |
| `pageSize` | string | yes | Page size. Default: `10`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pagination": {},
      "payload": [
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
| `pagination` | object | Legacy pagination metadata containing page, pageSize, and totalCount. |
| `payload` | array<object> | Legacy customers list payload. |

## Native endpoint

Through the native Momence API, this operation is `GET /Customers` (base URL `https://momence.com/_api/primary/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-customers.md) for the provider-specific parameters and requirements.

