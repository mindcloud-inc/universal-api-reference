# Crisp: List Visitors

Retrieves visitors from Crisp.

```
POST https://connect.mindcloud.co/v2/universal/apps/crisp/actions/list-visitors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crisp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crisp/actions/list-visitors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "websiteId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crisp/actions/list-visitors/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "websiteId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `websiteId` | string | yes | The website identifier. |
| `pageNumber` | number | no | Page number for visitors paging. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "avatar": "string",
      "capabilities": [
        "string"
      ],
      "email": "ava@example.com",
      "geolocation": {},
      "inboxId": "string",
      "initiated": true,
      "lastPage": {},
      "locales": [
        "string"
      ],
      "nickname": "Ava Chen",
      "sessionId": "string",
      "timezone": 1,
      "useragent": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `avatar` | string |  |
| `capabilities` | array<string> |  |
| `email` | string |  |
| `geolocation` | object |  |
| `inboxId` | string |  |
| `initiated` | boolean |  |
| `lastPage` | object |  |
| `locales` | array<string> |  |
| `nickname` | string |  |
| `sessionId` | string |  |
| `timezone` | number |  |
| `useragent` | string |  |

## Native endpoint

Through the native Crisp API, this operation is `GET /website/:website_id/visitors/list/:page_number` (base URL `https://api.crisp.chat/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-visitors.md) for the provider-specific parameters and requirements.

