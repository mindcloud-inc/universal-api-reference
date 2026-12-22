# ClickMeeting: List Conference Files

Retrieves files for a conference in ClickMeeting.

```
POST https://connect.mindcloud.co/v2/universal/apps/clickMeeting/actions/list-conference-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClickMeeting `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clickMeeting/actions/list-conference-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "room_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clickMeeting/actions/list-conference-files/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "room_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `room_id` | number | yes | Conference room identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "conversion_progress": 1,
      "document_type": "string",
      "id": 1,
      "name": "Ava Chen",
      "status": "string",
      "status_message": "string",
      "upload_date": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `conversion_progress` | number | Conversion progress percentage. |
| `document_type` | string | Document type. |
| `id` | number | File identifier. |
| `name` | string | File name. |
| `status` | string | Conversion status. |
| `status_message` | string | Conversion status message. |
| `upload_date` | date | Upload timestamp. |
| `url` | string | File download URL. |

## Native endpoint

Through the native ClickMeeting API, this operation is `GET file-library/conferences/{{room_id}}` (base URL `https://api.clickmeeting.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-conference-files.md) for the provider-specific parameters and requirements.

