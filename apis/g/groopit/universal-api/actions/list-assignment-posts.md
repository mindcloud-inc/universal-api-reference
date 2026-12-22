# Groopit: List Assignment Posts



```
POST https://connect.mindcloud.co/v2/universal/apps/groopit/actions/list-assignment-posts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Groopit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/groopit/actions/list-assignment-posts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "assignmentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/groopit/actions/list-assignment-posts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "assignmentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `assignmentId` | string | yes | Groopit assignment identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CreatorEmail": "ava@example.com",
      "CreatorId": "string",
      "Id": "string",
      "Timestamp": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CreatorEmail` | string | Creator email when present. |
| `CreatorId` | string | Groopit creator identifier when present. |
| `Id` | string | Unique Groopit post identifier. |
| `Timestamp` | date | When the post was created. |

## Native endpoint

Through the native Groopit API, this operation is `GET /Assignments(:assignmentId)/Posts` (base URL `https://app.groopit.co/odata`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-assignment-posts.md) for the provider-specific parameters and requirements.

