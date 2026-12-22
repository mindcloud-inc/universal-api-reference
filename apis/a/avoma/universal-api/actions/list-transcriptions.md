# Avoma: List Transcriptions

Retrieves transcriptions from Avoma.

```
POST https://connect.mindcloud.co/v2/universal/apps/avoma/actions/list-transcriptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Avoma `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/avoma/actions/list-transcriptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fromDate": "string",
    "toDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/avoma/actions/list-transcriptions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fromDate": "string",
      "toDate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fromDate` | string | yes | Retrieve transcriptions for meetings started at or after this UTC datetime. Use ISO 8601 unless meeting UUID is provided. |
| `toDate` | string | yes | Retrieve transcriptions for meetings started at or before this UTC datetime. Use ISO 8601 unless meeting UUID is provided. |
| `meetingUuid` | string | no | Unique ID of the meeting for which transcriptions will be fetched. |
| `page` | number | no | Page number for pagination when meeting UUID is not provided. |
| `pageSize` | number | no | Number of items per page when meeting UUID is not provided. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "meetingUuid": "string",
      "modified": "2026-05-07T12:00:00.000Z",
      "speakers": [
        {
          "email": "ava@example.com",
          "id": 1,
          "isRep": true,
          "name": "Ava Chen"
        }
      ],
      "transcript": [
        {
          "speakerId": 1,
          "timestamps": [
            1
          ],
          "transcript": "string"
        }
      ],
      "transcriptionVttUrl": "https://example.com",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `meetingUuid` | string |  |
| `modified` | date |  |
| `speakers[].email` | string |  |
| `speakers[].id` | number |  |
| `speakers[].isRep` | boolean |  |
| `speakers[].name` | string |  |
| `transcript[].speakerId` | number |  |
| `transcript[].timestamps[]` | number |  |
| `transcript[].transcript` | string |  |
| `transcriptionVttUrl` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native Avoma API, this operation is `GET /v1/transcriptions/` (base URL `https://api.avoma.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-transcriptions.md) for the provider-specific parameters and requirements.

