# Catalog Machine: Start Shopify Import

Starts a Shopify import job in Catalog Machine.

```
POST https://connect.mindcloud.co/v2/universal/apps/catalogMachine/actions/start-shopify-import/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Catalog Machine `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/catalogMachine/actions/start-shopify-import/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/catalogMachine/actions/start-shopify-import/run', {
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
      "JobId": "string",
      "Status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `JobId` | string |  |
| `Status` | string |  |

## Native endpoint

Through the native Catalog Machine API, this operation is `GET /import/shopify/sync` (base URL `https://www.catalogmachine.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/start-shopify-import.md) for the provider-specific parameters and requirements.

