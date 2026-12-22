# Avoma: Get Meeting Segments

Retrieves segments for a meeting from Avoma.

```
POST https://connect.mindcloud.co/v2/universal/apps/avoma/actions/get-meeting-segments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Avoma `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/avoma/actions/get-meeting-segments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/avoma/actions/get-meeting-segments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uuid` | string | yes | Unique ID of the meeting. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "intro": [
        1
      ],
      "meeting": [
        1
      ],
      "overview": [
        1
      ],
      "pricing": [
        1
      ],
      "speakerSegments": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `intro` | array<number> |  |
| `meeting` | array<number> |  |
| `overview` | array<number> |  |
| `pricing` | array<number> |  |
| `speakerSegments` | object |  |

## Native endpoint

Through the native Avoma API, this operation is `GET /v1/meeting_segments/` (base URL `https://api.avoma.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-meeting-segments.md) for the provider-specific parameters and requirements.

