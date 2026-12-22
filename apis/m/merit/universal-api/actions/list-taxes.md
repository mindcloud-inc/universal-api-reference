# Merit: List Taxes



```
POST https://connect.mindcloud.co/v2/universal/apps/merit/actions/list-taxes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Merit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/merit/actions/list-taxes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/merit/actions/list-taxes/run', {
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
      "code": "string",
      "countryCode": {},
      "countryId": 1,
      "id": "string",
      "name": "Ava Chen",
      "nameEN": "Ava Chen",
      "nameRU": "Ava Chen",
      "nonActive": true,
      "taxPct": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `countryCode` | object |  |
| `countryId` | number |  |
| `id` | string |  |
| `name` | string |  |
| `nameEN` | string |  |
| `nameRU` | string |  |
| `nonActive` | boolean |  |
| `taxPct` | number |  |

## Native endpoint

Through the native Merit API, this operation is `POST v1/gettaxes` (base URL `https://aktiva.merit.ee/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-taxes.md) for the provider-specific parameters and requirements.

