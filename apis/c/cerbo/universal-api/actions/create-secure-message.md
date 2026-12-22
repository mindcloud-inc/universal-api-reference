# Cerbo: Create Secure Message

Creates a secure patient message in Cerbo.

```
POST https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/create-secure-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cerbo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/create-secure-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subject": "string",
    "note": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cerbo/actions/create-secure-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subject": "string",
      "note": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `patient_id` | number | no |  |
| `subject` | string | yes | between 1 and 54 characters long |
| `note` | string | yes | at least 10 characters long |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dr_id` | number | no | A valid ID of a non-archived, non-resource user who should respond to the message |
| `reply` | string | no | how the patient would like to receive a response |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "portal_queue_id": 1,
      "result": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `portal_queue_id` | number |  |
| `result` | boolean |  |

## Native endpoint

Through the native Cerbo API, this operation is `POST /patients/:patient_id/portal/secure_messages` (base URL `https://{{credentials.tenant}}.md-hq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-secure-message.md) for the provider-specific parameters and requirements.

