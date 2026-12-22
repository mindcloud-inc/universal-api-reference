# Lemcal: Get Meeting Type

Retrieves a meeting type from Lemcal.

```
POST https://connect.mindcloud.co/v2/universal/apps/lemcal/actions/get-meeting-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lemcal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lemcal/actions/get-meeting-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lemcal/actions/get-meeting-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `_id` | string | yes | The ID of the meeting type to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "color": "string",
      "duration": 1,
      "meetingLink": "https://example.com",
      "meetingLocations": [
        {}
      ],
      "name": "Ava Chen",
      "privacy": "string",
      "status": "string",
      "type": "string",
      "userId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `color` | string |  |
| `duration` | number |  |
| `meetingLink` | string |  |
| `meetingLocations` | array<object> |  |
| `name` | string |  |
| `privacy` | string |  |
| `status` | string |  |
| `type` | string |  |
| `userId` | string |  |

## Native endpoint

Through the native Lemcal API, this operation is `GET /meetingTypes/:_id` (base URL `https://api.lemcal.com/api/lemcal`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-meeting-type.md) for the provider-specific parameters and requirements.

