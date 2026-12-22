# Verifalia: Submit Validation Job

Creates a new email validation job in Verifalia.

```
POST https://connect.mindcloud.co/v2/universal/apps/verifalia/actions/submit-validation-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Verifalia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verifalia/actions/submit-validation-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/verifalia/actions/submit-validation-job/run', {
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
| `waitTime` | number | no | Milliseconds to wait for job completion before Verifalia returns immediately. Valid range: 0 to 30000. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "entries": [
        {}
      ],
      "overview": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entries` | array<object> | Validation entries returned with the snapshot when available. |
| `overview` | object | The validation job overview payload. |

## Native endpoint

Through the native Verifalia API, this operation is `POST /email-validations` (base URL `https://api-1.verifalia.com/v2.7`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/submit-validation-job.md) for the provider-specific parameters and requirements.

