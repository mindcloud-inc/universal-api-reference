# Leadboxer: Update Segment

Updates an existing segment in Leadboxer.

```
POST https://connect.mindcloud.co/v2/universal/apps/leadboxer/actions/update-segment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leadboxer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadboxer/actions/update-segment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "segmentId": 1,
    "segmentName": "Ava Chen",
    "accountId": "string",
    "type": "string",
    "emailView": "ava@example.com",
    "notificationType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadboxer/actions/update-segment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "segmentId": 1,
      "segmentName": "Ava Chen",
      "accountId": "string",
      "type": "string",
      "emailView": "ava@example.com",
      "notificationType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `segmentId` | number | yes | The segment ID. |
| `segmentName` | string | yes | The segment name. |
| `accountId` | string | yes | The Leadboxer account ID. |
| `type` | string | yes | Segment visibility type. |
| `emailView` | string | yes | Email view type. |
| `notificationType` | string | yes | Notification frequency. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Leadboxer API returns.

## Native endpoint

Through the native Leadboxer API, this operation is `PUT /v1/segments/{{segmentId}}` (base URL `https://data.leadboxer.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-segment.md) for the provider-specific parameters and requirements.

