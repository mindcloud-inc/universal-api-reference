# Loopy Loyalty: List Campaigns



```
POST https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/list-campaigns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Loopy Loyalty `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/list-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/list-campaigns/run', {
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
        "design": {
          "backgroundColor": "string",
          "textColor": "string"
        },
        "id": "string",
        "name": "Ava Chen",
        "status": 1,
        "updateTime": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value.createTime` | string | Campaign create timestamp. |
| `value.design.backgroundColor` | string | Campaign background color. |
| `value.design.textColor` | string | Campaign text color. |
| `value.id` | string | Campaign ID. |
| `value.name` | string | Campaign name. |
| `value.status` | number | Campaign status. |
| `value.updateTime` | string | Campaign update timestamp. |

## Native endpoint

Through the native Loopy Loyalty API, this operation is `GET /campaigns` (base URL `https://api.loopyloyalty.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-campaigns.md) for the provider-specific parameters and requirements.

