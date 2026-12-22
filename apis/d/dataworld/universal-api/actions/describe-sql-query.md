# data.world: Describe a SQL Query

Describes a SQL query in data.world.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataworld/actions/describe-sql-query/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a data.world `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataworld/actions/describe-sql-query/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataworld/actions/describe-sql-query/run', {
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
      "fields": [
        {
          "name": "Ava Chen",
          "type": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fields[].name` | string |  |
| `fields[].type` | string |  |

## Native endpoint

Through the native data.world API, this operation is `POST /sql/{owner}/{id}/describe` (base URL `https://api.data.world/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/describe-sql-query.md) for the provider-specific parameters and requirements.

