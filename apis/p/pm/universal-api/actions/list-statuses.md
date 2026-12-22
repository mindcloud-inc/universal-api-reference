# 5pm: List Statuses

Retrieves project statuses from 5pm.

```
POST https://connect.mindcloud.co/v2/universal/apps/pm/actions/list-statuses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 5pm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pm/actions/list-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pm/actions/list-statuses/run', {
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
      "data": {
        "item": [
          {
            "alias": {
              "_cdata": "string"
            },
            "id": "string",
            "is_final": "string",
            "name": {
              "_cdata": "Ava Chen"
            }
          }
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.item[].alias._cdata` | string | Status alias from saved runtime output. |
| `data.item[].id` | string | Status identifier from saved runtime output. |
| `data.item[].is_final` | string | Final-state flag from saved runtime output. |
| `data.item[].name._cdata` | string | Status name from saved runtime output. |

## Native endpoint

Through the native 5pm API, this operation is `GET /service/get/metainfo/getStatuses` (base URL `{{credentials.workspaceUrl}}/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-statuses.md) for the provider-specific parameters and requirements.

