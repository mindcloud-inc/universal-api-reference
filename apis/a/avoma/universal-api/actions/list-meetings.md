# Avoma: List Meetings

Retrieves meetings from Avoma.

```
POST https://connect.mindcloud.co/v2/universal/apps/avoma/actions/list-meetings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Avoma `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/avoma/actions/list-meetings/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/avoma/actions/list-meetings/run', {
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
| `fromDate` | string | yes | Retrieve meetings started at or after this UTC datetime. Use ISO 8601, for example 2026-03-01T00:00:00Z. |
| `toDate` | string | yes | Retrieve meetings started at or before this UTC datetime. Use ISO 8601, for example 2026-03-18T23:59:59Z. |
| `pageSize` | number | no | Number of meetings to return per page. Default: `10`. |
| `isCall` | boolean | no | Filter for voice call meetings or video meetings. |
| `isInternal` | boolean | no | Filter for internal-only or external meetings. |
| `attendeeEmails` | string | no | Comma-separated attendee emails; meetings with any matching attendee are returned. |
| `includeCrmAssociations` | boolean | no | Include CRM associations in the response. Default: `false`. |
| `order` | string | no | Sort meetings by start time ascending or descending. Default: `-start_at`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attendees": [
        {
          "email": "ava@example.com",
          "name": "Ava Chen",
          "responseStatus": "string",
          "uuid": "string"
        }
      ],
      "created": "2026-05-07T12:00:00.000Z",
      "endAt": "2026-05-07T12:00:00.000Z",
      "modified": "2026-05-07T12:00:00.000Z",
      "organizerEmail": "ava@example.com",
      "processingStatus": "string",
      "purpose": {
        "label": "string",
        "uuid": "string"
      },
      "recordingUuid": "string",
      "startAt": "2026-05-07T12:00:00.000Z",
      "state": "string",
      "subject": "string",
      "type": {
        "label": "string",
        "uuid": "string"
      },
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attendees[].email` | string |  |
| `attendees[].name` | string |  |
| `attendees[].responseStatus` | string |  |
| `attendees[].uuid` | string |  |
| `created` | date |  |
| `endAt` | date |  |
| `modified` | date |  |
| `organizerEmail` | string |  |
| `processingStatus` | string |  |
| `purpose.label` | string |  |
| `purpose.uuid` | string |  |
| `recordingUuid` | string |  |
| `startAt` | date |  |
| `state` | string |  |
| `subject` | string |  |
| `type.label` | string |  |
| `type.uuid` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native Avoma API, this operation is `GET /v1/meetings/` (base URL `https://api.avoma.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-meetings.md) for the provider-specific parameters and requirements.

