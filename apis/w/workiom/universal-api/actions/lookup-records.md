# Workiom: Lookup Records

Finds records in Workiom by lookup criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/workiom/actions/lookup-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Workiom `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workiom/actions/lookup-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/workiom/actions/lookup-records/run', {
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
      "items": [
        {
          "name": "Ava Chen",
          "value": "string"
        }
      ],
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items[].name` | string |  |
| `items[].value` | string |  |
| `totalCount` | number |  |

## Native endpoint

Through the native Workiom API, this operation is `POST /api/services/app/Data/Lookup` (base URL `https://api.workiom.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-records.md) for the provider-specific parameters and requirements.

