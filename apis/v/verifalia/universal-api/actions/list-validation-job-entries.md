# Verifalia: List Validation Job Entries

Retrieves entries from an email validation job in Verifalia.

```
POST https://connect.mindcloud.co/v2/universal/apps/verifalia/actions/list-validation-job-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Verifalia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verifalia/actions/list-validation-job-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/verifalia/actions/list-validation-job-entries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Verifalia validation job ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "classification": "string",
      "completedOn": "string",
      "emailAddress": "ava@example.com",
      "index": 1,
      "inputData": "string",
      "isDisposableEmailAddress": true,
      "isFreeEmailAddress": true,
      "isRoleAccount": true,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `classification` | string | The validation classification such as Deliverable or Undeliverable. |
| `completedOn` | string | When Verifalia completed validation for the entry. |
| `emailAddress` | string | The normalized email address when recognized. |
| `index` | number | The zero-based entry index. |
| `inputData` | string | The original email input submitted to Verifalia. |
| `isDisposableEmailAddress` | boolean | Whether the address is considered disposable. |
| `isFreeEmailAddress` | boolean | Whether the address belongs to a free email provider. |
| `isRoleAccount` | boolean | Whether the address appears to be a role account. |
| `status` | string | The validation status code. |

## Native endpoint

Through the native Verifalia API, this operation is `GET /email-validations/{id}/entries` (base URL `https://api-1.verifalia.com/v2.7`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-validation-job-entries.md) for the provider-specific parameters and requirements.

