# Ayrshare: Recommend Hashtags

Finds hashtag suggestions by keyword in Ayrshare.

```
POST https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/recommend-hashtags/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ayrshare `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/recommend-hashtags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keyword": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/recommend-hashtags/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "keyword": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `keyword` | string | yes | Single keyword to get recommended hashtags from TikTok. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "hashtags": [
        {}
      ],
      "message": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number | Ayrshare error code. |
| `hashtags` | array<object> | Recommended hashtag records. |
| `message` | string | Recommendation or error message. |
| `status` | string | Response status. |

## Native endpoint

Through the native Ayrshare API, this operation is `GET /hashtags/recommend` (base URL `https://api.ayrshare.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/recommend-hashtags.md) for the provider-specific parameters and requirements.

