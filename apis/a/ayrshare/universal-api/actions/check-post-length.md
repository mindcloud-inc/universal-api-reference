# Ayrshare: Check Post Length

Checks post length against platform limits in Ayrshare.

```
POST https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/check-post-length/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ayrshare `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/check-post-length/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "post": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/check-post-length/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "post": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `post` | string | yes | Post text to calculate weighted length for. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `platform` | string | no | Optional platform context for the post length check. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "blueskyWeightedLength": 1,
      "facebookWeightedLength": 1,
      "instagramWeightedLength": 1,
      "linkedInWeightedLength": 1,
      "tikTokWeightedLength": 1,
      "twitterValid": true,
      "twitterWeightedLength": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `blueskyWeightedLength` | number | Weighted length for Bluesky. |
| `facebookWeightedLength` | number | Weighted length for Facebook. |
| `instagramWeightedLength` | number | Weighted length for Instagram. |
| `linkedInWeightedLength` | number | Weighted length for LinkedIn. |
| `tikTokWeightedLength` | number | Weighted length for TikTok. |
| `twitterValid` | boolean | Whether text is valid for X/Twitter length. |
| `twitterWeightedLength` | number | Weighted length for X/Twitter. |

## Native endpoint

Through the native Ayrshare API, this operation is `POST /post/checkPostWeight` (base URL `https://api.ayrshare.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-post-length.md) for the provider-specific parameters and requirements.

