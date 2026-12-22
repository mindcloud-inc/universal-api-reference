# DitLead: Validate Mailbox SMTP IMAP



```
POST https://connect.mindcloud.co/v2/universal/apps/ditLead/actions/validate-mailbox-smtp-imap/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DitLead `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ditLead/actions/validate-mailbox-smtp-imap/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ditLead/actions/validate-mailbox-smtp-imap/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `imap.host` | string | no |  |
| `imap.password` | string | no |  |
| `imap.port` | string | no |  |
| `imap.username` | string | no |  |
| `smtp.emailAddress` | string | no |  |
| `smtp.host` | string | no |  |
| `smtp.password` | string | no |  |
| `smtp.port` | string | no |  |
| `smtp.secure` | boolean | no |  |
| `smtp.username` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": [
        "string"
      ],
      "eventId": [
        "string"
      ],
      "success": true,
      "updatedAt": [
        "string"
      ],
      "url": [
        "https://example.com"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | array<string> |  |
| `eventId` | array<string> |  |
| `success` | boolean |  |
| `updatedAt` | array<string> |  |
| `url` | array<string> |  |

## Native endpoint

Through the native DitLead API, this operation is `POST /v1/mailbox/validate` (base URL `https://api.ditlead.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-mailbox-smtp-imap.md) for the provider-specific parameters and requirements.

