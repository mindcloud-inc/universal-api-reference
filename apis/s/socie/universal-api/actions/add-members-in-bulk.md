# Socie: Add Members in Bulk



```
POST https://connect.mindcloud.co/v2/universal/apps/socie/actions/add-members-in-bulk/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Socie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socie/actions/add-members-in-bulk/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socie/actions/add-members-in-bulk/run', {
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "emailAddress": "ava@example.com",
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | When the member was created in Socie. |
| `emailAddress` | string | The member email address. |
| `id` | string | The Socie member id. |

## Native endpoint

Through the native Socie API, this operation is `POST /api/v1/members/_bulk` (base URL `https://api.socie.nl`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-members-in-bulk.md) for the provider-specific parameters and requirements.

