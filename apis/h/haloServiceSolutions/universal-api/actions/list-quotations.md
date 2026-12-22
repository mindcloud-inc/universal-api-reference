# Halo Service Solutions: List Quotations

Retrieves quotations from Halo Service Solutions.

```
POST https://connect.mindcloud.co/v2/universal/apps/haloServiceSolutions/actions/list-quotations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Halo Service Solutions `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/haloServiceSolutions/actions/list-quotations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/haloServiceSolutions/actions/list-quotations/run', {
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
      "quotes": [
        {}
      ],
      "record_count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `quotes` | array<object> | Quotation rows |
| `record_count` | number |  |

## Native endpoint

Through the native Halo Service Solutions API, this operation is `GET /Quotation` (base URL `https://mindcloud.halopsa.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-quotations.md) for the provider-specific parameters and requirements.

