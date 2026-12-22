# Runn: List Holiday Group Holidays



```
POST https://connect.mindcloud.co/v2/universal/apps/runn/actions/list-holiday-group-holidays/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Runn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/runn/actions/list-holiday-group-holidays/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "holidayGroupId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/runn/actions/list-holiday-group-holidays/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "holidayGroupId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `holidayGroupId` | number | yes | Runn holiday group ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "nextCursor": "string",
      "values": [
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
| `nextCursor` | string | Cursor for the next page of results, or null. |
| `values` | array<object> | Holidays in the holiday group. |

## Native endpoint

Through the native Runn API, this operation is `GET /holiday-groups/{{holidayGroupId}}/holidays` (base URL `https://api.runn.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-holiday-group-holidays.md) for the provider-specific parameters and requirements.

