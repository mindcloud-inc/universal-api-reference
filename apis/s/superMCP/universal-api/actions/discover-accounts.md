# SuperMCP: Discover Accounts



```
POST https://connect.mindcloud.co/v2/universal/apps/superMCP/actions/discover-accounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SuperMCP `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superMCP/actions/discover-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dataSourceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/superMCP/actions/discover-accounts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dataSourceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dataSourceId` | string | yes | Supermetrics data source ID, such as GAWA for Google Analytics 4 or AW for Google Ads. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | string | no | Optional case-insensitive account filter against account ID, name, or group. |
| `compress` | boolean | no | Return a compact TOON response instead of JSON when supported. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accounts": [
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
| `accounts` | array<object> | Connected accounts for the requested data source. |

## Native endpoint

Through the native SuperMCP API, this operation is `POST /mcp/accounts_discovery` (base URL `https://mcp.supermetrics.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/discover-accounts.md) for the provider-specific parameters and requirements.

