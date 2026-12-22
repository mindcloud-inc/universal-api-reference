# FogBugz: List Mailboxes

Retrieves mailboxes from FogBugz.

```
POST https://connect.mindcloud.co/v2/universal/apps/fogBugz/actions/list-mailboxes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FogBugz `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fogBugz/actions/list-mailboxes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fogBugz/actions/list-mailboxes/run', {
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
      "ixMailbox": 1,
      "sEmail": "ava@example.com",
      "sEmailUser": "ava@example.com",
      "sTemplate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ixMailbox` | number | Mailbox ID. |
| `sEmail` | string | Mailbox email address. |
| `sEmailUser` | string | Mailbox sender identity. |
| `sTemplate` | string | Mailbox email signature template. |

## Native endpoint

Through the native FogBugz API, this operation is `POST /listMailboxes` (base URL `{{credentials.siteUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-mailboxes.md) for the provider-specific parameters and requirements.

