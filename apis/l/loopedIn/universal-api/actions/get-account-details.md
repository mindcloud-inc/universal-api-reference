# LoopedIn: Get Account Details

Retrieves account details from LoopedIn.

```
POST https://connect.mindcloud.co/v2/universal/apps/loopedIn/actions/get-account-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LoopedIn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loopedIn/actions/get-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loopedIn/actions/get-account-details/run', {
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
      "announcementCategories": [
        {}
      ],
      "created": "string",
      "feedbackCategories": [
        {}
      ],
      "id": "string",
      "ideaCategories": [
        {}
      ],
      "objectives": [
        {}
      ],
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `announcementCategories` | array<object> |  |
| `created` | string |  |
| `feedbackCategories` | array<object> |  |
| `id` | string |  |
| `ideaCategories` | array<object> |  |
| `objectives` | array<object> |  |
| `title` | string |  |

## Native endpoint

Through the native LoopedIn API, this operation is `GET /account` (base URL `https://api.loopedin.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-details.md) for the provider-specific parameters and requirements.

