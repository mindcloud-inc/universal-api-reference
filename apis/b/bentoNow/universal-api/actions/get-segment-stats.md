# Bento Now: Get Segment Stats

Retrieves subscriber statistics for a Bento Now segment.

```
POST https://connect.mindcloud.co/v2/universal/apps/bentoNow/actions/get-segment-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bento Now `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bentoNow/actions/get-segment-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "segmentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bentoNow/actions/get-segment-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "segmentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `segmentId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "subscriberCount": 1,
      "unsubscriberCount": 1,
      "userCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `subscriberCount` | number |  |
| `unsubscriberCount` | number |  |
| `userCount` | number |  |

## Native endpoint

Through the native Bento Now API, this operation is `GET /v1/stats/segment` (base URL `https://app.bentonow.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-segment-stats.md) for the provider-specific parameters and requirements.

