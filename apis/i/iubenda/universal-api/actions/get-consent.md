# iubenda: Get Consent

Retrieves a consent from iubenda.

```
POST https://connect.mindcloud.co/v2/universal/apps/iubenda/actions/get-consent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a iubenda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iubenda/actions/get-consent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "consentId": "73430ae8-6382-42e3-8c57-943f59867467"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iubenda/actions/get-consent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "consentId": "73430ae8-6382-42e3-8c57-943f59867467"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `consentId` | string | yes | Unique identifier of the consent event Example: `73430ae8-6382-42e3-8c57-943f59867467`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "ip_address": "string",
      "legal_notices": [
        {}
      ],
      "owner": "string",
      "preferences": {},
      "proof_documents": [
        "string"
      ],
      "proofs": [
        {}
      ],
      "source": "string",
      "subject": {},
      "timestamp": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `ip_address` | string |  |
| `legal_notices` | array<object> |  |
| `owner` | string |  |
| `preferences` | object |  |
| `proof_documents` | array |  |
| `proofs` | array<object> |  |
| `source` | string |  |
| `subject` | object |  |
| `timestamp` | string |  |

## Native endpoint

Through the native iubenda API, this operation is `GET /consent/:id` (base URL `https://consent.iubenda.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-consent.md) for the provider-specific parameters and requirements.

