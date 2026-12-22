# Dropbox Sign: List API Apps

Retrieves API apps from Dropbox Sign.

```
POST https://connect.mindcloud.co/v2/universal/apps/dropboxSign/actions/list-api-apps/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dropbox Sign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dropboxSign/actions/list-api-apps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dropboxSign/actions/list-api-apps/run', {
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
      "callbackUrl": {},
      "clientId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "domain": "string",
      "domains": [
        "string"
      ],
      "isApproved": true,
      "name": "Ava Chen",
      "oauth": {},
      "options": {
        "canInsertEverywhere": true
      },
      "ownerAccount": {
        "accountId": "string",
        "emailAddress": "ava@example.com"
      },
      "whiteLabelingOptions": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `callbackUrl` | object |  |
| `clientId` | string |  |
| `createdAt` | date |  |
| `domain` | string |  |
| `domains[]` | string |  |
| `isApproved` | boolean |  |
| `name` | string |  |
| `oauth` | object |  |
| `options.canInsertEverywhere` | boolean |  |
| `ownerAccount.accountId` | string |  |
| `ownerAccount.emailAddress` | string |  |
| `whiteLabelingOptions` | object |  |

## Native endpoint

Through the native Dropbox Sign API, this operation is `GET /api_app/list` (base URL `https://api.hellosign.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-api-apps.md) for the provider-specific parameters and requirements.

