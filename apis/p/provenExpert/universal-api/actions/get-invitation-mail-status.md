# ProvenExpert: Get Invitation Mail Status

Retrieves the status of an invitation mailing in ProvenExpert.

```
POST https://connect.mindcloud.co/v2/universal/apps/provenExpert/actions/get-invitation-mail-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProvenExpert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/provenExpert/actions/get-invitation-mail-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data.id": "9959c18c32976a5453e704c0c6b28be5"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/provenExpert/actions/get-invitation-mail-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "data.id": "9959c18c32976a5453e704c0c6b28be5"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `data.id` | string | yes | ID of the invitation mailing returned by Create Invitation Mail. Example: `9959c18c32976a5453e704c0c6b28be5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": {
        "all": 1,
        "error": 1,
        "pending": 1,
        "sent": 1
      },
      "created": 1,
      "list": {
        "error": [
          "string"
        ],
        "pending": [
          "string"
        ],
        "sent": [
          "string"
        ]
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count.all` | number | Total recipients in the mailing. |
| `count.error` | number | Number of emails that could not be sent. |
| `count.pending` | number | Number of emails still pending delivery. |
| `count.sent` | number | Number of emails already sent. |
| `created` | number | Unix timestamp for when the mailing was created. |
| `list.error` | array<string> | Recipients whose emails failed to send. |
| `list.pending` | array<string> | Recipients whose emails are still pending delivery. |
| `list.sent` | array<string> | Recipients whose emails were already sent. |
| `status` | string | Current mailing delivery status returned by ProvenExpert. |

## Native endpoint

Through the native ProvenExpert API, this operation is `POST /invite/mail/status` (base URL `https://www.provenexpert.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-invitation-mail-status.md) for the provider-specific parameters and requirements.

