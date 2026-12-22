# Avoma: List Notes

Retrieves notes from Avoma.

```
POST https://connect.mindcloud.co/v2/universal/apps/avoma/actions/list-notes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Avoma `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/avoma/actions/list-notes/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/avoma/actions/list-notes/run', {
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
| `fromDate` | string | yes | Retrieve notes for meetings started at or after this UTC datetime. Use ISO 8601. |
| `toDate` | string | yes | Retrieve notes for meetings started at or before this UTC datetime. Use ISO 8601. |
| `pageSize` | number | no | Number of records returned per response. Default: `5`. |
| `outputFormat` | string | no | Format of notes to return: json, html, or markdown. Default: `json`. |
| `meetingUuid` | string | no | Unique ID of the meeting for which notes will be fetched. |
| `customCategory` | string | no | Unique ID of the custom category to filter notes by. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "2026-05-07T12:00:00.000Z",
      "data": [
        {}
      ],
      "modified": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | date |  |
| `data` | array<object> |  |
| `modified` | date |  |

## Native endpoint

Through the native Avoma API, this operation is `GET /v1/notes/` (base URL `https://api.avoma.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-notes.md) for the provider-specific parameters and requirements.

