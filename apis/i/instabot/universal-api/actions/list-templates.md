# Instabot: List Templates

Retrieves templates from Instabot.

```
POST https://connect.mindcloud.co/v2/universal/apps/instabot/actions/list-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instabot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instabot/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instabot/actions/list-templates/run', {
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
      "bot": {
        "objectId": 1
      },
      "description": "string",
      "id": "string",
      "imageFile": {
        "contentType": "string",
        "devCompanyS3Id": "string",
        "isPublic": true,
        "name": "Ava Chen",
        "objectId": 1,
        "s3Id": "string",
        "url": "https://example.com",
        "urlExpiresAt": "2026-05-07T12:00:00.000Z"
      },
      "isActive": true,
      "paymentSubscriptionType": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bot.objectId` | number |  |
| `description` | string |  |
| `id` | string |  |
| `imageFile.contentType` | string |  |
| `imageFile.devCompanyS3Id` | string |  |
| `imageFile.isPublic` | boolean |  |
| `imageFile.name` | string |  |
| `imageFile.objectId` | number |  |
| `imageFile.s3Id` | string |  |
| `imageFile.url` | string |  |
| `imageFile.urlExpiresAt` | date |  |
| `isActive` | boolean |  |
| `paymentSubscriptionType` | string |  |
| `title` | string |  |

## Native endpoint

Through the native Instabot API, this operation is `GET /instabot/templates` (base URL `https://api.instabot.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-templates.md) for the provider-specific parameters and requirements.

