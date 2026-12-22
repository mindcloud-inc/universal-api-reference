# snapADDY: Get Participant Attachment



```
POST https://connect.mindcloud.co/v2/universal/apps/snapADDY/actions/get-participant-attachment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a snapADDY `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/snapADDY/actions/get-participant-attachment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "questionnaireId": "string",
    "participantId": "string",
    "attachmentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/snapADDY/actions/get-participant-attachment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "questionnaireId": "string",
      "participantId": "string",
      "attachmentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `questionnaireId` | string | yes | Questionnaire identifier |
| `participantId` | string | yes | Participant identifier |
| `attachmentId` | string | yes | Attachment identifier |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | string |  |

## Native endpoint

Through the native snapADDY API, this operation is `GET /visitreport/v1/attachment/:questionnaireId/:participantId/:attachmentId` (base URL `https://api.snapaddy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-participant-attachment.md) for the provider-specific parameters and requirements.

