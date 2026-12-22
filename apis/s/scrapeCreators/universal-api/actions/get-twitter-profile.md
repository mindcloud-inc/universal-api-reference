# Scrape Creators: Get Twitter Profile

Retrieves a Twitter profile from Scrape Creators.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-twitter-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scrape Creators `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-twitter-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "handle": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-twitter-profile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "handle": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `handle` | string | yes | Twitter handle |

## Response

```json
{
  "success": true,
  "data": [
    {
      "__typename": "Ava Chen",
      "affiliates_highlighted_label": {},
      "avatar": {},
      "business_account": {},
      "core": {},
      "creator_subscriptions_count": 1,
      "credits_remaining": 1,
      "dm_permissions": {},
      "has_hidden_subscriptions_on_profile": true,
      "highlights_info": {},
      "id": "string",
      "is_blue_verified": true,
      "legacy": {},
      "location": {},
      "privacy": {},
      "rest_id": "string",
      "success": true,
      "tipjar_settings": {},
      "verification": {},
      "verification_info": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `__typename` | string |  |
| `affiliates_highlighted_label` | object |  |
| `avatar` | object |  |
| `business_account` | object |  |
| `core` | object |  |
| `creator_subscriptions_count` | number |  |
| `credits_remaining` | number |  |
| `dm_permissions` | object |  |
| `has_hidden_subscriptions_on_profile` | boolean |  |
| `highlights_info` | object |  |
| `id` | string |  |
| `is_blue_verified` | boolean |  |
| `legacy` | object |  |
| `location` | object |  |
| `privacy` | object |  |
| `rest_id` | string |  |
| `success` | boolean |  |
| `tipjar_settings` | object |  |
| `verification` | object |  |
| `verification_info` | object |  |

## Native endpoint

Through the native Scrape Creators API, this operation is `GET /v1/twitter/profile` (base URL `https://api.scrapecreators.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-twitter-profile.md) for the provider-specific parameters and requirements.

