# Walmart: Bulk Item Enrollment for Walmart+

Manage item participation in the Walmart+ program.

```
POST https://connect.mindcloud.co/v2/universal/apps/walmart/actions/bulk-item-enrollment-for-walmart-plus/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Walmart `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/walmart/actions/bulk-item-enrollment-for-walmart-plus/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/walmart/actions/bulk-item-enrollment-for-walmart-plus/run', {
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
| `feedType` | list<string> | no | Allowed: `PROGRAM_ACTIONS` Default: `PROGRAM_ACTIONS`. |
| `fileName` | file | no |  |
| `requestType` | string | no | `WALMART_PLUS_SFF` - Specifies the type of request for the Walmart+ SFF (Seller-Fulfilled) program. Default: `WALMART_PLUS_SFF`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "feedId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `feedId` | string | A unique identifier, which is returned by the Bulk Upload API, used to track and manage the status of the feed file. |

## Native endpoint

Through the native Walmart API, this operation is `POST /v3/feeds` (base URL `https://{{credentials.environment}}.walmartapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/bulk-item-enrollment-for-walmart-plus.md) for the provider-specific parameters and requirements.

