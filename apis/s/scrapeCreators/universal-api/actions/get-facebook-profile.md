# Scrape Creators: Get Facebook Profile

Retrieves a Facebook profile from Scrape Creators.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-facebook-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scrape Creators `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-facebook-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-facebook-profile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | Facebook profile URL |
| `getBusinessHours` | boolean | no | Include business hours when available |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "adLibrary": {},
      "businessHours": [
        {}
      ],
      "category": "string",
      "coverPhoto": {},
      "creationDate": "string",
      "credits_remaining": 1,
      "email": "ava@example.com",
      "followerCount": 1,
      "id": "string",
      "isBusinessPageActive": true,
      "likeCount": 1,
      "name": "Ava Chen",
      "pageIntro": "string",
      "phone": "string",
      "priceRange": "string",
      "profilePhoto": {},
      "profilePicLarge": "string",
      "profilePicMedium": "string",
      "profilePicSmall": "string",
      "rating": "string",
      "services": "string",
      "success": true,
      "url": "https://example.com",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string |  |
| `adLibrary` | object |  |
| `businessHours` | array<object> |  |
| `category` | string |  |
| `coverPhoto` | object |  |
| `creationDate` | string |  |
| `credits_remaining` | number |  |
| `email` | string |  |
| `followerCount` | number |  |
| `id` | string |  |
| `isBusinessPageActive` | boolean |  |
| `likeCount` | number |  |
| `name` | string |  |
| `pageIntro` | string |  |
| `phone` | string |  |
| `priceRange` | string |  |
| `profilePhoto` | object |  |
| `profilePicLarge` | string |  |
| `profilePicMedium` | string |  |
| `profilePicSmall` | string |  |
| `rating` | string |  |
| `services` | string |  |
| `success` | boolean |  |
| `url` | string |  |
| `website` | string |  |

## Native endpoint

Through the native Scrape Creators API, this operation is `GET /v1/facebook/profile` (base URL `https://api.scrapecreators.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-facebook-profile.md) for the provider-specific parameters and requirements.

