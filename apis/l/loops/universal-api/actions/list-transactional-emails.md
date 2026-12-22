# Loops: List Transactional Emails

Retrieves transactional emails from your Loops account.

```
POST https://connect.mindcloud.co/v2/universal/apps/loops/actions/list-transactional-emails/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Loops `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loops/actions/list-transactional-emails/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loops/actions/list-transactional-emails/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "dataVariables": [
        "string"
      ],
      "id": "string",
      "lastUpdated": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dataVariables` | array<string> | Template data variable names accepted by this transactional email. |
| `id` | string | Transactional email ID. |
| `lastUpdated` | string | Last updated timestamp returned by Loops. |
| `name` | string | Transactional email name. |

## Native endpoint

Through the native Loops API, this operation is `GET /transactional` (base URL `https://app.loops.so/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-transactional-emails.md) for the provider-specific parameters and requirements.

