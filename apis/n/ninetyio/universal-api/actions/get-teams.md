# Ninety.io: Get Teams

Retrieves teams from Ninety.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/ninetyio/actions/get-teams/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ninety.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ninetyio/actions/get-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ninetyio/actions/get-teams/run', {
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
      "_id": "string",
      "companyId": "string",
      "deleted": true,
      "name": "Ava Chen",
      "project": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `companyId` | string |  |
| `deleted` | boolean |  |
| `name` | string |  |
| `project` | boolean |  |

## Native endpoint

Through the native Ninety.io API, this operation is `GET /v1/teams` (base URL `https://api.public.ninety.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-teams.md) for the provider-specific parameters and requirements.

