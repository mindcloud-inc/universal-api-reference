# Weekdone: List Objective Comments

Lists comments for an objective in Weekdone.

```
POST https://connect.mindcloud.co/v2/universal/apps/weekdone/actions/list-objective-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Weekdone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weekdone/actions/list-objective-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "objectiveId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weekdone/actions/list-objective-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "objectiveId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `objectiveId` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comments": [
        {}
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comments` | array<object> |  |
| `status` | string |  |

## Native endpoint

Through the native Weekdone API, this operation is `GET objective/:objectiveId/comments` (base URL `https://api.weekdone.com/1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-objective-comments.md) for the provider-specific parameters and requirements.

