# iubenda: Get Latest Consent for Subject

Retrieves the latest consent for a subject from iubenda.

```
POST https://connect.mindcloud.co/v2/universal/apps/iubenda/actions/get-latest-consent-for-subject/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a iubenda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iubenda/actions/get-latest-consent-for-subject/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subjectId": "bd86b950-af4b-4a4f-9792-1690c18d42f1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iubenda/actions/get-latest-consent-for-subject/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subjectId": "bd86b950-af4b-4a4f-9792-1690c18d42f1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subjectId` | string | yes | Unique identifier of the subject whose latest consent should be returned Example: `bd86b950-af4b-4a4f-9792-1690c18d42f1`. |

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

Through the native iubenda API, this operation is `GET /beta/subjects/:id/consent/last` (base URL `https://consent.iubenda.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-latest-consent-for-subject.md) for the provider-specific parameters and requirements.

