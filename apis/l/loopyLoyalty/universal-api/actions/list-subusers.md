# Loopy Loyalty: List Subusers



```
POST https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/list-subusers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Loopy Loyalty `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/list-subusers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/list-subusers/run', {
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
      "value": {
        "createTime": "string",
        "id": "string",
        "label": "string",
        "location": {
          "id": "string",
          "name": "Ava Chen"
        },
        "parent": "string",
        "status": "string",
        "updateTime": "string",
        "username": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value.createTime` | string | Creation timestamp. |
| `value.id` | string | Subuser ID. |
| `value.label` | string | Subuser label. |
| `value.location.id` | string | Assigned location ID. |
| `value.location.name` | string | Assigned location name. |
| `value.parent` | string | Parent user ID. |
| `value.status` | string | Subuser status. |
| `value.updateTime` | string | Last update timestamp. |
| `value.username` | string | Subuser username. |

## Native endpoint

Through the native Loopy Loyalty API, this operation is `GET /subusers` (base URL `https://api.loopyloyalty.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-subusers.md) for the provider-specific parameters and requirements.

