# Cliengo: Get Site



```
POST https://connect.mindcloud.co/v2/universal/apps/cliengo/actions/get-site/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cliengo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cliengo/actions/get-site/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cliengo/actions/get-site/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Identifier of the Cliengo site. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activeEmailEvents": {},
      "activeWebsiteEmails": true,
      "assignPriority": [
        "string"
      ],
      "autoAssign": [
        "string"
      ],
      "availableSmartTriggers": [
        "string"
      ],
      "companyId": "string",
      "creationDate": "2026-05-07T12:00:00.000Z",
      "deleted": true,
      "email": "ava@example.com",
      "enableChat": true,
      "id": "string",
      "isWhatsAppApi": true,
      "isWhatsAppBusiness": true,
      "isWhatsAppChat": true,
      "isWhatsAppLite": true,
      "labs": {},
      "scriptInstalled": true,
      "tags": [
        "string"
      ],
      "title": "string",
      "url": "https://example.com",
      "webScriptWasCopied": true,
      "whatsAppApiStatus": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeEmailEvents` | object |  |
| `activeWebsiteEmails` | boolean |  |
| `assignPriority` | array<string> |  |
| `autoAssign` | array<string> |  |
| `availableSmartTriggers` | array<string> |  |
| `companyId` | string |  |
| `creationDate` | date |  |
| `deleted` | boolean |  |
| `email` | string |  |
| `enableChat` | boolean |  |
| `id` | string |  |
| `isWhatsAppApi` | boolean |  |
| `isWhatsAppBusiness` | boolean |  |
| `isWhatsAppChat` | boolean |  |
| `isWhatsAppLite` | boolean |  |
| `labs` | object |  |
| `scriptInstalled` | boolean |  |
| `tags` | array<string> |  |
| `title` | string |  |
| `url` | string |  |
| `webScriptWasCopied` | boolean |  |
| `whatsAppApiStatus` | string |  |

## Native endpoint

Through the native Cliengo API, this operation is `GET /sites/:id` (base URL `https://api.cliengo.com/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-site.md) for the provider-specific parameters and requirements.

