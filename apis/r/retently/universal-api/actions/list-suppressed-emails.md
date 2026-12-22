# Retently: List Suppressed Emails

Retrieves a list of suppressed emails from Retently.

```
POST https://connect.mindcloud.co/v2/universal/apps/retently/actions/list-suppressed-emails/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Retently `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/retently/actions/list-suppressed-emails/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/retently/actions/list-suppressed-emails/run', {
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
      "addedBy": "string",
      "createdAt": "string",
      "email": "ava@example.com",
      "id": "string",
      "note": "string",
      "reason": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addedBy` | string |  |
| `createdAt` | string |  |
| `email` | string |  |
| `id` | string |  |
| `note` | string |  |
| `reason` | string |  |

## Native endpoint

Through the native Retently API, this operation is `GET /api/v2/suppressions/emails` (base URL `https://app.retently.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-suppressed-emails.md) for the provider-specific parameters and requirements.

