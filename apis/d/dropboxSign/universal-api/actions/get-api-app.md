# Dropbox Sign: Get API App

Retrieves an API app from Dropbox Sign by client ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/dropboxSign/actions/get-api-app/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dropbox Sign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dropboxSign/actions/get-api-app/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "client_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dropboxSign/actions/get-api-app/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "client_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `client_id` | string | yes | The client ID of the API App to retrieve. |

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

Through the native Dropbox Sign API, this operation is `GET /api_app/:client_id` (base URL `https://api.hellosign.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-api-app.md) for the provider-specific parameters and requirements.

