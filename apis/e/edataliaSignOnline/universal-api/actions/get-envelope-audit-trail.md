# edatalia Sign Online: Get Envelope Audit Trail

Retrieves an envelope audit trail from edatalia Sign Online.

```
POST https://connect.mindcloud.co/v2/universal/apps/edataliaSignOnline/actions/get-envelope-audit-trail/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a edatalia Sign Online `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/edataliaSignOnline/actions/get-envelope-audit-trail/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentSetId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/edataliaSignOnline/actions/get-envelope-audit-trail/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documentSetId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `documentSetId` | string | yes | Identifier of the envelope whose audit trail should be retrieved. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "documentId": "string",
      "eventDateTime": "2026-05-07T12:00:00.000Z",
      "eventType": 1,
      "recipientId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `documentId` | string |  |
| `eventDateTime` | date |  |
| `eventType` | number |  |
| `recipientId` | string |  |

## Native endpoint

Through the native edatalia Sign Online API, this operation is `GET /PSC/v40/DocumentSet/AuditTrail/:documentSetId` (base URL `https://restapi.firmar.online`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-envelope-audit-trail.md) for the provider-specific parameters and requirements.

