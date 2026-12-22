# Steady: List Plans for Access Control

Retrieves plans for post access control in Steady.

```
POST https://connect.mindcloud.co/v2/universal/apps/steady/actions/list-plans-for-access-control/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Steady `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/steady/actions/list-plans-for-access-control/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/steady/actions/list-plans-for-access-control/run', {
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
      "data": [
        {
          "attributes": {
            "currency": "string",
            "giftable": true,
            "hidden": true,
            "name": "Ava Chen",
            "state": "string"
          },
          "id": "string",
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
| `data[].attributes.currency` | string |  |
| `data[].attributes.giftable` | boolean |  |
| `data[].attributes.hidden` | boolean |  |
| `data[].attributes.name` | string |  |
| `data[].attributes.state` | string |  |
| `data[].id` | string |  |
| `data[].type` | string |  |

## Native endpoint

Through the native Steady API, this operation is `GET /posts/plans_for_access_control` (base URL `https://steadyhq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-plans-for-access-control.md) for the provider-specific parameters and requirements.

