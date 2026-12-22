# SigParser: Parse Signature From JSON



```
POST https://connect.mindcloud.co/v2/universal/apps/sigParser/actions/parse-signature-from-json/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SigParser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sigParser/actions/parse-signature-from-json/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fromAddress": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sigParser/actions/parse-signature-from-json/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fromAddress": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fromAddress` | string | yes | Email address that must match the sender signature. |
| `fromName` | string | no | Sender name shown in the message. |
| `subject` | string | no | Email subject line. |
| `htmlBody` | string | no | HTML body for the email, if available. |
| `plainBody` | string | no | Plain-text body for the email, if available. |
| `date` | string | no | Email sent date. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "addressParts": {},
      "companyName": "Ava Chen",
      "duration": 1,
      "errors": [
        "string"
      ],
      "fromAddress": "string",
      "fromDisplayname": "Ava Chen",
      "jobTitle": "string",
      "links": [
        {}
      ],
      "phones": [
        {}
      ],
      "signature": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string | Parsed mailing address. |
| `addressParts` | object | Structured address parts. |
| `companyName` | string | Parsed company name. |
| `duration` | number | Processing duration in milliseconds. |
| `errors` | array<string> | Parsing errors returned by SigParser. |
| `fromAddress` | string | Parsed sender email address. |
| `fromDisplayname` | string | Parsed sender display name. |
| `jobTitle` | string | Parsed job title. |
| `links` | array<object> | Parsed links found in the signature. |
| `phones` | array<object> | Parsed phone numbers. |
| `signature` | string | Normalized email signature text. |

## Native endpoint

Through the native SigParser API, this operation is `POST /api/Parse/Email/Contact/JSON` (base URL `https://ipaas.sigparser.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/parse-signature-from-json.md) for the provider-specific parameters and requirements.

