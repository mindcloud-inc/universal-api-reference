# EmailListVerify: Find Contact Email

Finds a contact email in EmailListVerify by name or domain.

```
POST https://connect.mindcloud.co/v2/universal/apps/emailListVerify/actions/find-contact-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EmailListVerify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailListVerify/actions/find-contact-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emailListVerify/actions/find-contact-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Company email domain to search, such as example.com. |
| `firstName` | string | no | Optional contact first name. |
| `lastName` | string | no | Optional contact last name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "confidence": "string",
      "email": "ava@example.com",
      "internalResult": "string",
      "mxServer": "https://example.com",
      "mxServerIp": "string",
      "result": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `confidence` | string | Confidence level. |
| `email` | string | Possible contact email. |
| `internalResult` | string | Internal processing status. |
| `mxServer` | string | MX server hostname. |
| `mxServerIp` | string | MX server IP address. |
| `result` | string | Deliverability status. |

## Native endpoint

Through the native EmailListVerify API, this operation is `POST /api/findContact` (base URL `https://api.emaillistverify.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-contact-email.md) for the provider-specific parameters and requirements.

