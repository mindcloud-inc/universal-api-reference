# GoodDay.work: List Project History

Finds history entries for a GoodDay.work project.

```
POST https://connect.mindcloud.co/v2/universal/apps/goodDaywork/actions/list-project-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoodDay.work `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goodDaywork/actions/list-project-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "4uTCIw"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goodDaywork/actions/list-project-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "4uTCIw"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | GoodDay project ID. Default: `4uTCIw`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "eventType": "string",
      "id": "string",
      "momentCreated": "string",
      "params": {},
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `eventType` | string | History event type. |
| `id` | string | History event ID. |
| `momentCreated` | string | History event timestamp. |
| `params` | object | Event-specific payload. |
| `userId` | string | User associated with the history event. |

## Native endpoint

Through the native GoodDay.work API, this operation is `GET /project/:projectId/history` (base URL `https://api.goodday.work/2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-history.md) for the provider-specific parameters and requirements.

