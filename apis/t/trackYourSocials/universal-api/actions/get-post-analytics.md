# TrackYourSocials: Get Post Analytics

Retrieves engagement metrics for a social media post from TrackYourSocials.

```
POST https://connect.mindcloud.co/v2/universal/apps/trackYourSocials/actions/get-post-analytics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TrackYourSocials `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trackYourSocials/actions/get-post-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mediaLink": "https://instagram.com/p/ABC123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trackYourSocials/actions/get-post-analytics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mediaLink": "https://instagram.com/p/ABC123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mediaLink` | string | yes | URL of the social media content to analyze. Example: `https://instagram.com/p/ABC123`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comments": 1,
      "Likes": 1,
      "platform": "string",
      "post": "string",
      "success": true,
      "thumbnail": "string",
      "views": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comments` | number |  |
| `Likes` | number |  |
| `platform` | string |  |
| `post` | string |  |
| `success` | boolean |  |
| `thumbnail` | string |  |
| `views` | number |  |

## Native endpoint

Through the native TrackYourSocials API, this operation is `GET /api/v1/analytics` (base URL `https://trackyoursocials.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-post-analytics.md) for the provider-specific parameters and requirements.

