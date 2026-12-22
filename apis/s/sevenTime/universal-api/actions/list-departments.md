# Seven Time: List Departments

Retrieves departments from a Seven Time workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/sevenTime/actions/list-departments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seven Time `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sevenTime/actions/list-departments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sevenTime/actions/list-departments/run', {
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
      "departmentNumber": "string",
      "Id": "string",
      "isActive": true,
      "managerIds": [
        "string"
      ],
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `departmentNumber` | string |  |
| `Id` | string |  |
| `isActive` | boolean |  |
| `managerIds` | array<string> |  |
| `name` | string |  |

## Native endpoint

Through the native Seven Time API, this operation is `GET /departments` (base URL `https://app.seventime.se/api/2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-departments.md) for the provider-specific parameters and requirements.

