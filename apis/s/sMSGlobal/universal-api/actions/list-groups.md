# SMSGlobal: List Groups

Retrieves contact groups from the SMSGlobal account.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/list-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMSGlobal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/list-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/list-groups/run', {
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
      "groups": [
        {
          "contactCount": 1,
          "defaultOrigin": "string",
          "id": 1,
          "isGlobal": true,
          "keyword": "string",
          "name": "Ava Chen"
        }
      ],
      "limit": 1,
      "offset": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `groups[].contactCount` | number | Number of contacts in the group. |
| `groups[].defaultOrigin` | string | Default SMS origin for the group. |
| `groups[].id` | number | Contact group identifier. |
| `groups[].isGlobal` | boolean | Whether the group is globally visible to sub accounts. |
| `groups[].keyword` | string | Email-to-SMS keyword for the group. |
| `groups[].name` | string | Group name. |
| `limit` | number | Number of group rows returned. |
| `offset` | number | Pagination offset. |
| `total` | number | Total number of contact groups. |

## Native endpoint

Through the native SMSGlobal API, this operation is `GET /v2/group` (base URL `https://api.smsglobal.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-groups.md) for the provider-specific parameters and requirements.

