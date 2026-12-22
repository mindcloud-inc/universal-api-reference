# Memberstack: List Data Tables



```
POST https://connect.mindcloud.co/v2/universal/apps/memberstack/actions/list-data-tables/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Memberstack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/memberstack/actions/list-data-tables/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/memberstack/actions/list-data-tables/run', {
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
      "tables": [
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
| `tables` | array<object> | Array of data tables returned by Memberstack. |

## Native endpoint

Through the native Memberstack API, this operation is `GET /v2/data-tables` (base URL `https://admin.memberstack.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-data-tables.md) for the provider-specific parameters and requirements.

