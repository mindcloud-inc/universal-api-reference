# Dotdigital: Get All Campaigns With Filters

Retrieves campaigns from Dotdigital with optional filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/dotdigital/actions/get-all-campaigns-with-filters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dotdigital `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dotdigital/actions/get-all-campaigns-with-filters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dotdigital/actions/get-all-campaigns-with-filters/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | list<string> | no | One of: `Standard`, `Triggered`. |
| `tags` | string | no | Only campaigns that contain all supplied tags are returned. Accepts multiple values in one string, delimited by `,`. Example: `welcome`. |
| `sentDate` | date | no | Return campaigns sent on or after this UTC ISO-8601 date-time. Example: `2026-03-01`. |
| `statuses` | list<string> | no | Allowed values: Unsent, Sent, Sending, Paused, Cancelled, RequiresWorkflowApproval. One of: `Cancelled`, `Paused`, `RequiresWorkflowApproval`, `Sending`, `Sent`, `Unsent`. Accepts multiple values in one string, delimited by `,`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customReplyToAddress": "string",
      "fromAddress": {
        "email": "ava@example.com",
        "id": 1
      },
      "fromName": "Ava Chen",
      "htmlContent": "string",
      "id": 1,
      "isSplitTest": true,
      "name": "Ava Chen",
      "plainTextContent": "string",
      "replyAction": "string",
      "replyToAddress": "string",
      "sentDate": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "subject": "string",
      "tags": [
        [
          "string"
        ]
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customReplyToAddress` | string |  |
| `fromAddress` | object |  |
| `fromAddress.email` | string |  |
| `fromAddress.id` | number |  |
| `fromName` | string |  |
| `htmlContent` | string |  |
| `id` | number |  |
| `isSplitTest` | boolean |  |
| `name` | string |  |
| `plainTextContent` | string |  |
| `replyAction` | string |  |
| `replyToAddress` | string |  |
| `sentDate` | date |  |
| `status` | string |  |
| `subject` | string |  |
| `tags[]` | array<string> |  |
| `type` | string |  |

## Native endpoint

Through the native Dotdigital API, this operation is `GET /v2/campaigns/filtered` (base URL `https://r2-api.dotmailer.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-all-campaigns-with-filters.md) for the provider-specific parameters and requirements.

