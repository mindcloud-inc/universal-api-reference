# RecurPost: List Post History

Retrieves post history from RecurPost by social account.

```
POST https://connect.mindcloud.co/v2/universal/apps/recurPost/actions/list-post-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RecurPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recurPost/actions/list-post-history/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recurPost/actions/list-post-history/run', {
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
| `endDate` | string | no | End date for filtering history in Y-m-d H:i:s format. |
| `id` | string | yes | Social account ID from List Social Accounts. |
| `isGetVideoUpdates` | boolean | no | Include video posts in the response. |
| `startDate` | string | no | Start date for filtering history in Y-m-d H:i:s format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "message": "string",
      "status": 1,
      "total_posts": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `message` | string |  |
| `status` | number |  |
| `total_posts` | number |  |

## Native endpoint

Through the native RecurPost API, this operation is `POST /api/history_data` (base URL `https://social.recurpost.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-post-history.md) for the provider-specific parameters and requirements.

