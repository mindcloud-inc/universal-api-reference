# SEOTakeoff: Schedule Queued Article



```
POST https://connect.mindcloud.co/v2/universal/apps/sEOTakeoff/actions/schedule-queued-article/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SEOTakeoff `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sEOTakeoff/actions/schedule-queued-article/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "queueItemId": 1,
    "scheduledDate": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sEOTakeoff/actions/schedule-queued-article/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "queueItemId": 1,
      "scheduledDate": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `queueItemId` | number | yes | Queued article ID from Queue Article. |
| `scheduledDate` | date | yes | Date to schedule the queued article. |

## Response

```json
{
  "success": true,
  "data": [
    {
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
| `message` | string |  |
| `status` | string |  |

## Native endpoint

Through the native SEOTakeoff API, this operation is `POST /api/v1/article-queue/schedule` (base URL `https://api.seotakeoff.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/schedule-queued-article.md) for the provider-specific parameters and requirements.

